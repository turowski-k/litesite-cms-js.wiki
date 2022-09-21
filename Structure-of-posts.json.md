# Editing the posts index
The `data/posts.json` file contains headers for all post entries. You can refer to the example posts index in the `/sample` folder to examine the structure.

## Post entry
A post entry object contains following properties:

* `id`: this will be used when creating and resolving links to posts, so it shouldn't be changed, as it could break links in already created content or links that viewers pass around. Ideally should contain only alphanumeric characters and basic symbols, like dashes and underscores; avoid using slashes and question marks, as this will mess up routing
* `file` (optional): filename for the post entry, the file should reside in `data/posts` directory. When not provided, it defaults to the value of `id` field with `.md` extension
* `name`: name of the post that will be displayed on posts list and in post view
* `date`: date of the post, used for sorting posts; uses ISO format: `YYYY-MM-DD`
* `categories`: an array of strings with names of the categories the post belongs to
* `tags`: an array of strings with names of the tags the post belongs to