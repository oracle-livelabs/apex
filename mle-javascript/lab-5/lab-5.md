# Lab 5: Create photo thumbnails with Photon and WebAssembly

## Introduction

In Lab 4, you used JavaScript running in Oracle AI Database to extract EXIF metadata from uploaded photos. In this lab, you’ll use the same photos to create thumbnails with [Photon](https://silvia-odwyer.github.io/photon/), an image processing library written in Rust and distributed as WebAssembly (Wasm).

Photon comes in two parts. The Wasm binary contains the image processing routines. The JavaScript bindings give your MLE code a way to call those routines. You will register both as database modules, then use a small JavaScript wrapper to connect them to the photo upload process.

When you finish, the **Timeline** on Page 1 will display thumbnails for new uploads. Clicking a card will still open the original photo on Page 2. Resizing runs in the database, so the browser receives the finished thumbnail.

Estimated time to complete: 20 minutes.

### Prerequisites

- Complete Lab 4 and confirm that you can upload a photo and open its details.
- Use Oracle AI Database 26ai with MLE WebAssembly enabled and Oracle APEX 26.1 or later. Your parsing schema must be able to create MLE modules and update `MLE_EXIF_ENV`.
- Have a JPEG or PNG photo for the thumbnail exercise. Keep a post from Lab 4 in the timeline so you can verify that older posts still display.

### Objectives

In this lab, you will:

- Register Photon’s Wasm binary and JavaScript bindings as MLE modules. Then create a utility function to call the Photon API.
- Add Photon to the MLE environment you configured in Lab 3.
- Generate and store a thumbnail when a photo is uploaded.
- Display the thumbnail in the timeline and verify that the original is still available on the details page.

## Task 1: Prepare the table for thumbnails

In **SQL Workshop**, open **SQL Commands** and add two nullable columns to `MLE_DATA`:

| Column | Purpose |
| --- | --- |
| `THUMBNAIL_BLOB` | Stores the resized image as a BLOB. |
| `THUMBNAIL_MIME` | Stores the thumbnail’s media type so APEX can serve it correctly. |

```sql
<copy>
alter table MLE_DATA add (
    THUMBNAIL_BLOB blob,
    THUMBNAIL_MIME varchar2(128)
)
</copy>
```

The existing `FILE_BLOB` and `FILE_MIME` columns continue to hold the original image and its media type. Older posts will have empty thumbnail columns. In Task 4, you’ll configure the timeline to display the original for those posts.

## Task 2: Create the Photon modules and add their imports

WebAssembly modules are typically created from BLOBs, temporarily staged in a table. Start by creating the staging table in SQL Commands, still using **SQL Workshop** > **SQL Commands**:

```sql
<copy>
create table wasm_modules (
    module_name         varchar2(255) not null,
    module_version      varchar2(255),
    module_blob         blob,
    constraint pk_wasm_modules primary key (module_name, module_version)
);
</copy>
```

Use the matching Photon 0.3.3 files `photon_rs.js` and `photon_rs_bg.wasm` from your favourite Content Delivery Network (CDN) and load them into the `wasm_modules` table. The exact way how to do this depends on your environment. It's probably easiest to perform the loading of the blobs in Database Actions as [explained in the documentation](https://docs.oracle.com/en/database/oracle/sql-developer-web/26.3/sdweb/sql-page.html#GUID-88D1B5D3-88A7-4269-BE7A-C286B1E663DE__GUID-86478638-B05C-4666-9008-9E2CDDCDA902).

When populating the table, use the following values

| Module name | Module Version | Module BLOB |
| -- | -- | -- |
| `photon_rs.js` | `0.3.3` | click pencil, then load, locate file on disk, then click save |
| `photon_rs_bg.wasm` | `0.3.3` | click pencil, then load, locate file on disk, then click save |

Once both rows have been inserted into the table, click on commit to persist the information in the database.

Once both sources are staged, create the modules in the database using **SQL Workshop** > **SQL Commands** as follows:

```sql
<copy>
create or replace mle module photon
language javascript
using blob
    select
        module_blob
    from
        wasm_modules
    where
        module_name = 'photon_rs.js'
        and module_version = '0.3.3';
/

create or replace mle module photon_wasm
language wasm
using blob
    select
        module_blob
    from
        wasm_modules
    where
        module_name = 'photon_rs_bg.wasm'
        and module_version = '0.3.3';
/
</copy>
```

You can verify these modules have been created, you should see two rows returned.

```sql
<copy>
select
    module_name,
    language_name
from
    user_mle_modules
where
    module_name like 'PHOTON%'
</copy>
```

You now have both Photon WebAssembly module and its JavaScript bindings available. Switch to object browser to create another MLE JavaScript module named `PHOTON_THUMBNAIL` with the following code just as you did in lab 3. It will be used in the next step to generate and store the thumbnail.

```javascript
<copy>
import * as photon from "photon";
import source photonWasm from "photon-wasm";

export async function createThumbnail(postId) {
    const { rows } = session.execute(
        `select file_blob
           from mle_data
          where id = :id
            and lower(trim(file_mime)) in ('image/jpeg', 'image/png')`,
        { id: postId },
        { fetchInfo: { FILE_BLOB: { type: oracledb.UINT8ARRAY } } }
    );

    const bytes = rows[0]?.FILE_BLOB;
    if (!bytes?.length) {
        return false;
    }

    // Let initialization errors reach APEX so setup problems are visible.
    await photon.default({ module_or_path: photonWasm });

    let original;
    try {
        original = photon.PhotonImage.new_from_byteslice(bytes);
    } catch {
        // The timeline falls back to the original when decoding fails.
        return false;
    }

    let resized;
    let thumbnail;
    try {
        // Scale both dimensions to 10%, with a minimum of one pixel.
        const width = Math.max(1, Math.floor(original.get_width() / 10));
        const height = Math.max(1, Math.floor(original.get_height() / 10));

        resized = photon.resize(
            original,
            width,
            height,
            photon.SamplingFilter.Lanczos3
        );

        // Photon encodes get_bytes() output as PNG.
        thumbnail = OracleBlob.createTemporary(false);
        thumbnail.write(1, resized.get_bytes());

        const result = session.execute(
            `update mle_data
                set thumbnail_blob = :thumbnail,
                    thumbnail_mime = 'image/png'
              where id = :id`,
            {
                thumbnail: { val: thumbnail, type: oracledb.ORACLE_BLOB },
                id: postId
            }
        );

        return result.rowsAffected === 1;
    } finally {
        try {
            thumbnail?.freeTemporary();
        } finally {
            try {
                resized?.free();
            } finally {
                original.free();
            }
        }
    }
}
</copy>
```

Open **SQL Workshop** > **Object Browser** > **MLE Environments** and select `MLE_EXIF_ENV`. Add the three import mappings, following the same steps as in Lab 3. The wrapper uses the first two imports to initialize Photon. The APEX process uses `photo-thumbnail` to call the wrapper. Map `photon` to `PHOTON`, `photon-wasm` to `PHOTON_WASM`, and `photo-thumbnail` to `PHOTON_THUMBNAIL` in addition to the existing three mappings.

![Modified MLE env](./images/mle-env-including-photon.png)

## Task 3: Generate a thumbnail in the background

Use an APEX **Execution Chain** to generate the thumbnail after the upload request completes. APEX runs the chain in a separate session with a copy of the page’s session state. [APEX App Builder User’s Guide](https://docs.oracle.com/en/database/oracle/apex/26.1/htmdb/understanding-background-page-processing.html). Start by opening page 1 in **App Builder**.

1. Add a process named **Generate thumbnail in background** and set its type to **Execution Chain**. Enable **Run in Background** and set **Temporary File Handling** to **Ignore**. Leave **Submit Immediately** disabled so the job can read the committed photo from `MLE_DATA`.
1. Right-click the execution chain and select **Add Child Process**. Set **Name** to **Generate photo thumbnail**, **Type** to **Execute Code**, and **Language** to **JavaScript (MLE)**. Enter the following code:

    ```javascript
    <copy>
    const { createThumbnail } = await import("photo-thumbnail");
    await createThumbnail(apex.env.P1_ID);
    </copy>
    ```

1. Save the page.

You should see the execution chain the page designer as shown in this screenshot

![Execution chain on page 1](./images/page1-execution-chain.png)

The background process uses the post ID to read the original BLOB from `MLE_DATA`. Photon scales both dimensions to 10%, with a minimum of one pixel, then saves the PNG and its media type in the thumbnail columns. Unsupported or unreadable photos keep an empty thumbnail. If the module import or initialization fails, check the job under **Session** > **View Session State** > **Background Executions** on the Developer Toolbar.

## Task 4: Display the thumbnail in the timeline

On Page 1, select the **Timeline** Cards region and replace its SQL query with the following:

```sql
<copy>
select
    p.id,
    p.created_by as user_name,
    p.post_comment as comment_text,
    nvl(p.thumbnail_blob, p.file_blob) as file_blob,
    case
        when p.thumbnail_blob is not null then p.thumbnail_mime
        else p.file_mime
    end as file_mime,
    apex_util.get_since(p.created) as post_date
from mle_data p
order by p.created desc
</copy>
```

`NVL` returns the original image when the thumbnail BLOB is null. The `CASE` expression selects the MIME type for the same image. This lets cards display the original while the background process is running and for older posts that have no thumbnail.

In the Cards **Media** settings, keep **BLOB** as the source type, `FILE_BLOB` as the BLOB column, `FILE_MIME` as the MIME type column, and `ID` as the primary key column. The query keeps the existing column names, so the media settings can stay as they are. Save the page.

Page 2 already reads the original photo from `FILE_BLOB`. Open a card to see how the smaller timeline image and the original photo serve different purposes.

## Verify the application

1. Run the app and upload your sample photo. Confirm that its card displays an image on the timeline.
2. Wait for the background execution to finish, then reload the timeline. In **SQL Workshop**, inspect the new row. Confirm that both `FILE_BLOB` and `THUMBNAIL_BLOB` contain data and that `THUMBNAIL_MIME` is `image/png`.
3. Open the thumbnail image from the timeline in a new browser tab and check its actual dimensions. Each dimension should be 10% of the original, rounded down to a whole pixel with a minimum of one pixel. For example, a 4000 × 3000 photo becomes 400 × 300. The Cards layout also sizes images visually, so inspect the image itself.
4. Open the card’s photo details and confirm that the original and its EXIF information are still available.
5. Return to the timeline and confirm that the older post from Lab 4 still displays its image.

## Learn More

- [Oracle AI Database JavaScript Developer’s Guide: Introduction to Wasm Modules](https://docs.oracle.com/en/database/oracle/oracle-database/26/mlejs/introduction-wasm-modules.html)
- [Oracle AI Database JavaScript Developer’s Guide: Managing WebAssembly Modules in the Database](https://docs.oracle.com/en/database/oracle/oracle-database/26/mlejs/managing-wasm-modules-database.html)

## Acknowledgements

- **Author** -  Martin Bach, Senior Principal Product Manager
- **Last Updated By/Date** - Martin Bach, Senior Principal Product Manager, Nov 2026
