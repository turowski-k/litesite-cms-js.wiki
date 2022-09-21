# Editing the pages index
The `data/pages.json` file contains headers for all pages. You can refer to the example pages index in the `/sample` folder to examine the structure.

## Post entry
A post entry object contains following properties:

* `id`: this will be used when creating and resolving links to pages, so it shouldn't be changed, as it could break links in already created content or links that viewers pass around. Ideally should contain only alphanumeric characters and basic symbols, like dashes and underscores; avoid using slashes and question marks, as this will mess up routing
* `file` (optional): filename for the page entry, the file should reside in `data/pages` directory. When not provided, it defaults to the value of `id` field with `.md` extension
* `name`: name of the post that will be displayed in page view