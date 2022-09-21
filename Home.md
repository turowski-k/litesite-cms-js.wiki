# Welcome to the ListesiteJS wiki!
## What is LitesiteCMS.js
A lightweight CMS (or rather: blogging) engine coded in pure JavaScript. Runs entirely client-side, requires no installation process, backend setup or database. Can be hosted on any server that allows hosting static web pages and serves dynamic content itself. Contains no external code - no packages, no embedded scripts, no code copied off Stack Exchange.

### Why?
To test myself. Pardon the first person, but it's a personal project I created after finishing Colt Steele's [🔗The Web Developer Bootcamp](https://www.udemy.com/course/the-web-developer-bootcamp) on Udemy, which you might want to check out if you're interested in frontend, basics of backend and raising chickens. I wanted to see how hard it'd be to just dive in and create a working webapp from scratch. Not just a static website, mind you, but one able to dynamically serve data.

With one simple restriction - it should be possible to host in on a static webhost.

So... did it work? Yeah, definitely! Litesite CMS's first prerelease is... working. It is buggy, the code is mangled, but it does work. Without further ado, let's dive into the specifics of configuring and running Litesite CMS.

## Notice!
Given this is early stage of Litesite CMS development, take all the information inside this wiki with grain of salt, as **not all functionalities might be implemented yet**. What this wiki represents is the current vision of what Litesite CMS will offer in its final form (still, it might change over time).

## Installation and setup
The installation process is very straightforward. Download the code (either a release or straight from the repo), unzip it and upload the contents of `src` folder to the root of your webhost ftp (or whatever dir you want to serve as app's root). Next, create the configuration and entry files and upload them into the the `./data` directory. You can use the files inside `sample/data` to see the structure of the config files and/or read below the specifics.

### Editing the config files
There's three files that contain data required to run Litesite. These are:

- [[config.json|Structure of config.json]] which contains actual configuration data
- [[posts.json|Structure of posts.json]], an index file containing headers for all posts
- [[pages.json|Structure of pages.json]], an index file with headers for all pages

### Adding content
To add new content (pages, posts) to Litesite instance, first you have to create respective entries in specific directory - it's either `data/posts` for blog posts or `data/pages` for pages. This content will be parsed as Markdown (although you can embed HTML in it, in case you need more control over formatting).

Next, you need to add new entry to either posts or pages index file, as described in **Editing the config files** section.

## Advanced: themes and templating
With Litesite CMS, everything is possible - even creating your own themes. It's a bit complicated topic though and at this point pretty underdeveloped. Hopefully this will change in the future but for now you can read about it in separate article about [[themes and templating|Themes and templating]].