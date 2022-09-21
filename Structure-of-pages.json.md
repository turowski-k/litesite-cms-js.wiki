# What is this file for?
The `./data/pages.json` contains an index of all pages that will be available inside the Litesite installation. You can refer to the example pages index located in `sample/` folder of source code to examine the structure or use it as a base to create your own config.

## Properties
Pages entry is an array containing number of page entries. A page entry currently uses following properties:

- `id`: **string**, this will be used in url linking to this specific page (ex. `www.mylitesite.com/page/my-selected-id`), ideally should contain letters, numbers and hyphens (although it won't mind other characters, probably)
- `file`: **string**, filename of the file containing text for this specific page, needs to be provided with extension here, and the file itself must be located within `./pages` directory
- `name`: **string**, name of the page used as a header when displaying the page

## Structure

```json
{
    "pages": [
        {
            "id": "",
            "file": "",
            "name": ""
        }
    ]
}
```