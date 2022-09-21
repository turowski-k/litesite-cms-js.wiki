# A note on using viewmodel variables
When referencing a viewmodel variable, it has to be prefixed with `this.`, as the evaluator is run within the viewmodel. Both the evaluations and the conditionals and the iterators can as complex, as needed, such as `this.queryParams.category` or `this.queryParams.category.split(',').join(', ')` or `this.queryParams.category && this.queryParams.tag`.

# Using tags to create dynamic templates
Tags are used to perform logic on views and partials. Following tags are allowed:

## Variable evaluator
A tag `{{variable}}` evaluates variable within the viewmodel (ex. `hashParams.id`). It can also execute regular JS. Currently, using the variable evaluator is the simplest way to gather information on what data is available in each view. Simply write the viewmodel to console with `{{console.log(this)}}` and check dev tools' console tab for the viewmodel object. Wonky, I know.

## Partial
A tag `{{-partialname}}` renders a partial view, replacing the tag (ex. `partial.header` plugs in file `{themeFolder}/partials/partial.header.html`)

### Partial over iterator
A sub-type of partial, `{{-partialname|iterator}}` renders a partial view iterated over the iterator (ex. `partial.posts|header.posts`).

Note that within the iterator, the viewmodel is as follows: `{ iterator, parent }`, where `iterator` is current iteration of the provided array and `parent` is the parent object (view model). So, for example, `{{partial.posts|header.posts}}` iterates over posts array, where the `iterator` will be `header.posts[firstIterator]` and `parent` will be entire view model.

If within that iterator, another iteration is called, ex. `{{partial.tags|iterator.tags}}`, the `iterator` will be `header.posts[firstIterator].tags[secondIterator]` and parent will be `header.posts[firstIterator]`, and it will contain both itself as `iterator` and the view model as `parent`.

Complicated.

## Conditional
Allows for showing or removing parts of the layout based on some condition, the opening bracket is `{{?evaluator}}` and the closing bracket is `{{?}}`. This can be a global evaluation (ex. `true` or `1 >= 0`) but I'm not sure why someone would do that. Maybe for current date processing?

Another option is using the viewmodel to conditionally show or hide something (ex. `{{?posts.length > 0}}` to show content within only in case of posts in the header). Sample use would be something like that: `{{?posts.length > 0}}{{-partial.post-view|posts}}{{?}}`.

## Boilerplate
Allows for plugging in a boilerplate partial (for rendering a view inside of a boilerplate as opposed to rendering partials within the view). To include a boilerplate, use `{{=boilerplateName}}`, boilerplates are located where other partials are. To plug the view inside of the boilerplate, use `{{==}}` tag where content goes. Boilerplate allows using all the other tags (and probably boilerplate tag should work as well).

Boilerplate tag might start acting up when there's more than one tag of either type.