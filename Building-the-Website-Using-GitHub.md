As our team were not familiar with using GitHub at the start of making the website, we first familiarized ourselves with its basic environment with the help of its guides and tutorials:
- https://guides.github.com/activities/hello-world/#branch
- https://docs.github.com/en/free-pro-team@latest/github/writing-on-github
- https://guides.github.com/features/mastering-markdown/#examples
- https://guides.github.com/features/wikis/
- https://docs.github.com/en/free-pro-team@latest/github/working-with-github-pages

After making the first few changes to our README file, we also created the first pages of our Wiki for documentation. We slowly polished its contents and layouts in a logical fashion. Here, you can find the notes and drafts of the webpages' contents without having to access our Google document, as well as how the parts of the website modified from its default theme were done.

We started creating the team's website by following the simple steps instructed in []():
1. One of us created the repository for the group, initializing it with a `README.md` file.
2. We activated or launched our webpages through the method[<sup>1</sup>](https://docs.github.com/en/free-pro-team@latest/github/working-with-github-pages/creating-a-github-pages-site#creating-your-site) of creating a new branch called "`gh-pages`".
3. A GitHub Pages hosted static [Jekyll Theme](https://docs.github.com/en/free-pro-team@latest/github/working-with-github-pages/about-github-pages-and-jekyll), called "[Slate](https://github.com/pages-themes/slate)," was selected.
4. The default branch is then switched from "main" to "`gh-pages`". 
<br/>

## Creating the Contents or Webpages
The first time our repository's GitHub Pages was initialized, it automatically displayed the only Markdown file as the website's content. In order to change the landing page of the site, we needed to create an index file, first, in Markdown text language and file. After the first webpage is created (i.e., `index.md`), the other contents of the site were created next similarly as markdown or .md files.

Previewing the new site, it was immediately noticed that the theme lacked a navigation bar. And in the theme's sample, navigation was provided through manually coded hyperlinks. Our group wished for a more complete website to make up for its simplicity.

Using the theme's documentation found in its own GitHub repository and *gh-pages-template's* [sample](https://kutaybs.com/gh-pages-template/) and [repository](https://github.com/kbsezginel/gh-pages-template) as reference and guide, the site's navigation structure was modified by editing 
mms142-groupL-2020.github.io's `_config` yaml file (a.k.a. .yml file).

The next task needed to be done was creating the navigation bar which will automatically use the data input in the `_config.yml` file to generate hyperlinks leading to the site's webpages.

## The Navigation Bar
To create the navigation bar, we needed to study how the theme was constructed first. This can be done by studying the markdown pages, the layout files, and the stylesheet displayed and used in the theme's sample website.

Basically, there are three main file folders of the repository which will affect the appearance of the website:
1. the `/root` folder of the active branch (which is in this case, the "`gh-pages`" branch) which is where the files of the webpages or content are stored as markdown files. (Markdown files with a hashtag (`#`) in front of their names are pages hidden from the website or its visitors)
2. `_layouts` folder which will contain an HTML file called `default.html` that will serve as the layout template of the website's pages.
3. `assets/css` which will contain the stylesheet used in the site. The folder where images that will be used in the site will be stored in the same parent folder `assets` but in a different folder, called `images`. We followed the naming convention instructed by the jekyll theme we used.

### 1. Create the files and paths of the essential elements of the site
Using the guide provided in the theme's [README documentation](https://github.com/pages-themes/slate/blob/master/README.md):

#### The `_config.yml` file or theme's metadata:
1. We added the following lines to the group repository's `_config.yml` below the opening line already there:

| Sample | Changes to `_config.yml` |
| --- | --- |
| `title: [The title of your site]` | `title: Online News Sites as Disruptive Technology` |
| `description: [A short description of your site's purpose]` | `description: This webpage discusses how online distribution of news through online sites, with the addition of social media, is now a new current and common means for publishers to disseminate information to the public, and how people receive these.` |

#### Custom CSS stylesheet:
1. Create a file called `/assets/css/style.scss` in our site to add custom styles to the stylesheet.
2. Add the following content to the top of the file, exactly as shown to retain the theme's stylesheet:
```
---
---

@import "{{ site.theme }}";

```
3. And add any custom CSS (or Sass, including imports) you'd like immediately after the `@import line`. Since we didn't plan on changing the theme's Sass variables, we didn't set new values before the `@import` line in our stylesheet.

#### Layouts
To change the theme's HTML layout:
1. [Copy the original template](https://github.com/pages-themes/slate/blob/master/_layouts/default.html) from the theme's repository
*(Pro-tip: click "raw" to make copying easier)*

2. Create a file called `/_layouts/default.html` in your site
3. Paste the default layout content copied in the first step
4. Customize the layout as you'd like

<br/>

### 2. Apply the layouts to the pages and create the navigation bar
Using `[gh-pages-template](https://kutaybs.com/gh-pages-template/setup)` setup as guide:
1. To apply the layout:

2. To add links to the navigation bar:


<br/>

### 3. Customize the style of the website

#### The navigation bar

#### The banner

<br/>

## Problems Encountered and Solutions
