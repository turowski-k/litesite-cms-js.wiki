# Editing the config file
The `data/config.json` contains settings that allow customizing the look of Litesite. You can refer to the example config in the `/sample` folder to examine the structure. Currently, following properties are being used:

* `menu`: entries for main nav menu

## Menu array
Menu contains an array of objects, each defining a separate entry in the main nav menu of the website. Following properties are required for each object:

* `name`: displayed name in the menu
* `type`: type of the link, can be `page` (linking to a page), `blog` (linking to a blog post) or `special` (special pages)
* `id`: the id of the linked page or blog post, for type "special", see below

### Special type
When using `special` as the `type` of a menu entry, the `id` is used to define what special page the menu entry links to.

Type `posts` displays a list of post entries. This type allows using some extra properties:

* `limit`: the amount of posts displayed on the list; when not used, defaults to 20
* `categories`: an array of strings - names of categories that the posts will be filtered against (an OR comparison)
* `tags`: an array of strings - names of tags that posts will be filtered against (an OR comparison)