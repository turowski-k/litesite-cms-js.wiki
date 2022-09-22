# A note on using the viewmodel
Each time Litesite CMS renders a view, it passes to the templating module a viewmodel containing data such as variables from the router or query, Litesite config, index of entries or header and content of viewed entry. The current simplest way to examine what is being passed to a specific view is to create an empty view and use an evaluator to log the viewmodel to console. It's done like this: {{console.log(this)}}.

Wonky, I know.

When referencing viewmodel variables, prefix them with `this.` keyword, as the evaluator runs from within the viewmodel. All tags can be as specific or comples, as needed, as their value is evaluated with `eval()` function. The only thing that needs to contain pure string is the partial name part of tags (for partials, partials over iterator or boilerplate).

# Using tags to create dynamic templates
Tags are used to perform logic on views and partials. Following tags are allowed:

## Evaluator
Evaluator tags are simple double curly brace: `{{this.myValue}}`.

An evaluator tag is either a property within the provided viewmodel or a piece of JS code. Evaluation is performed from within the root of viewmodel and as such, refering to viewmodel properties must be prefixed with `this` keyword.

## Partial
Partial tags are double curly brace with hyphen: `{{-partial.view}}`.

A partial tag indicates a place in the view where layout module will plug the parsed contents of a partial view located inside `{themedir}/partials` directory. Partial views need to have `.html` extension and they can contain more tags. Partials have access to same viewmodel as the view.

### Partial over iterator
A type of partial, double curly brace with hyphen, followed by partial name, pipe and iterator: `{{-partialname|iterator}}`.

A partial over iterator tag plugs a parsed partial view just like regular partial. The only difference is that layout renderer will iterate over `iterator` and render the partial for each iteration.

Not that within the iterated partial, the viewmodel is as follows: `{ iterator, parent }` where `iterator` is the current variable within the iterated set and `parent` is the parent object (viewmodel available to partial from which partial over iterator was called). For example, `{{partial.posts|this.header.posts}}` iterates over posts array. The `iterator` will be `header.posts[i]` and `parent` will be original viewmodel.

However, if a partial over iterator is called from within another partial over iterator, ex. `{{partial.tags|this.iterator.tags}}`, inside the `partial.tags` partial, the `iterator` will be `header.posts[i].tags[j]` and `parent` will be `header.posts[i]`. Additionally, `parent` will contain both itself as `iterator` property and the complete viewmodel as `parent` property.

Complicated. I'm really sorry about that.

## Conditional
Conditional tag is double curly brace and question mark: `{{?evaluator}}` for opening and `{{?}}` for closing the conditional.

Anything between these tags will be processed and rendered only if the provided evaluator will evaluate to `true`. This can be done either on viewmodel (ex. `{{?this.tags !== undefined}}`) or can be a global evaluation (ex. `{{?1>=0}}`) although I'm not sure why anyone would do that.

## Boilerplate
Boilerplate tag is a double curly brace and equal sign: `{{=boilerplateName}}` for defining the boilerplate partial and `{{==}}` inside boilerplate partial for indicating where original view contents should go.

Boilerplating allows to reverse the flow of embedding - instead of plugging parsed partials into view or parent partials, boilerplate will have the contents of parsed view (along with its partials) plugged into itself. Boilerplate partial is located inside `{themedir}/partials` directory. Boileerplate has to have `.html` extension and it can contain more tags. Boilerplate has access to same viewmodel as the view.

To include a boilerplate, use `{{=boilerplateName}}` as the first line of all views that need to use that boilerplate. Different views can utilize different boilerplates. To define where the view should be plugged inside the boilerplate, use `{{==}}` tag.

Boilerplating logic might start acting up when there's more than one tag of either type inside entire structure of view, boilerplate and partials used.