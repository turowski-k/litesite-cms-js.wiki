# What is this file for?
The `./data/posts.json` contains an index of all blog posts that will be available inside the Litesite installation. You can refer to the example posts index located in `sample/` folder of source code to examine the structure or use it as a base to create your own config.

## Properties
Posts entry is an array containing number of post entries. A post entry currently uses following properties:

- `id`: **string**, this will be used in url linking to this specific post (ex. `www.mylitesite.com/blog/my-selected-id`), ideally should contain letters, numbers and hyphens (although it won't mind other characters, probably)
- `file`: **string**, filename of the file containing text for this specific post, needs to be provided with extension here, and the file itself must be located within `./posts` directory
- `name`: **string**, name of the page used as a header when displaying the blog post
- `date`: **string**, date when the post was published, ideally should be in ISO format (so `YYYY-MM-DD`)
- `categories`: **array of strings**, contains list of categories under which the post will be listed; just like with tags, there's no list of preset categories, these are calculated on the fly from the index file
- `tags`: **array of strings**, contains list of tags under which the post will be listed
- `blurb`: **string (optional)**, contains the blurb (a short text describing the post, displayed under the post entry on post list)

## Structure

```json
{
    "posts": [
        {
            "id": "",
            "file": "",
            "name": "",
            "date": "",
            "categories": [ "" ],
            "tags": [ "" ],
            "blurb": ""
        }
    ]
}
```