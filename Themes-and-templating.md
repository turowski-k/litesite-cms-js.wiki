# Themes
Themes are sets of views that offer different browsing experience for Litesite CMS. Installing a theme is very simple - just upload the folder with your new theme to the `./litesitejs/themes` directory and change the `settings.theme` property inside the [[config file|Structure-of-config.json]].

In order to support all functionalities of Litesite CMS, each theme needs to provide following views:

- `{themedir}/views/blog.html` for list of all blog posts
- `{themedir}/views/blog-view.html` for displaying a specific post
- `{themedir}/views/page-view.html` for displaying a specific page

# Displaying variables
You can make use of evaluators as described in [[tags|Tags-in-templating]] in order to display variables being passed from the ~~backend~~... ~~frontend-backend~~... frontbackend.

# Templating
Litesite CMS has its own templating engine that allows embedding partial views inside of views and embedding the view within a boilerplate partial. In order to make use of templates, see the **Partial** section in the [[tags|Tags-in-templating]] article.