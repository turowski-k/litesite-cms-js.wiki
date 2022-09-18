Tags are used to perform logic on views and partials. Following tags are allowed:

* `{{variable}}` - evaluates variable within the viewmodel (ex. `hashParams.id`)
* `{{-partialname}}` - renders a partial view, replacing the tag (ex. `partial.header` plugs in file `{themeFolder}/partials/partial.header.html`)
* `{{-partialname|iterator}}` - renders a partial view iterated over the iterator (ex. `partial.posts|header.posts`)[1]

[1] Note that within the iterator, the viewmodel is as follows: `{ iterator, parent }`, where `iterator` is current iteration of the provided array and `parent` is the parent object (view model). So, for example, `{{partial.posts|header.posts}}` iterates over posts array, where the `iterator` will be `header.posts[firstIterator]` and `parent` will be entire view model.

If within that iterator, another iteration is called, ex. `{{partial.tags|iterator.tags}}`, the `iterator` will be `header.posts[firstIterator].tags[secondIterator]` and parent will be `header.posts[firstIterator]`, and it will contain both itself as `iterator` and the view model as `parent`.

Complicated.