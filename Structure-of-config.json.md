# What is this file for?
The `./data/config.json` contains entries for settings that affect the look and feel of Litesite, including things such as theme, main navigation menu structure, contents of the footer or what the home page will redirect the user to. You can refer to the example config located in `sample/` folder of source code to examine the structure or use it as a base to create your own config.

## Properties
Currently, following properties are being used:

- `settings`: **object**, contains basic settings for the website
- `menu`: **object**, defines links visible in the main navigation menu
- `home`: **object**, defines default page to display when entering root path or invalid path

## Settings
Within menu you can find several entries dedicated to configuring look and feel of your Litesite installation.

These currently are:

- `theme`: **string**, name of theme to be used, themes are located inside `./litesitejs/themes` directory; all that is needed is uploading a theme folder with its contents to this directory to make that theme available for use
- `title`: **string**, title of the website, used both as the title of the window and the title displayed on the website
- `footer`: **object**, contains detailed settings on how footer should behave
- - `footer.year`: **number**, year in which website was established (used for calculating what year to display next to &copy; notice)
- - `footer.notice`: **string**, text to be displayed by the copyright notice, HTML should be ok
- - `footer.hidePoweredBy`: **bool**, enable to hide the "powered by Litesite" entry
- - `footer.hideToTheTop`: **bool**, enable to hide the button that scrolls the view to the top

## Menu
An array that contains objects, each describing a separate entry in the main navigation menu.

Currently, each of these objects can have following properties:

- `name`: **string**, name to be displayed in the menu
- `type`: **string**, a type of link, these can be:
- - `"blog"`, the link will direct the user to either a specific blog post (if `id` is provided) or the list of all blog entries
- - `"pages"`, the link will direct the user to a page (`id` parameter is required in this case, there's no pages list view)
- `id`: **string**, if provided, it states to which entry of set type the link will direct to
- `category`: **array of strings**, contains a list of categories the blog entries will be filtered by (`id` must not be set in this case)
- `tag`: **array of strings**, works just like `category` property, just filters by provided tags

## Structure
```json
{
    "settings": {
        "theme": "",
        "title": "",
        "footer": {
            "year": 0,
            "notice": "",
            "hidePoweredBy": false,
            "hideToTheTop": false
        }
    },
    "home": {
        "type": "",
        "id": ""
    },
    "menu": [
        {
            "name": "",
            "type": "",
            "id": "",
            "category": [ "" ],
            "tag": [ "" ]
        }
    ]
}
```