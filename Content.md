# Structure

In each page folder, there should only be 1 main file named `index.md`.
This mimics the URL path and keeps everything relative and simple. Other folders
that store images or extra files used by pages can be stored in their own folder
or next to a page file.

## Example

```
pages/
  1.11/
    administering-clusters
      index.md
      backup-and-restore
        index.md
   ...
   index.md
  1.10/
   index.md
   ...
  services/
    jenkins/
      index.md
      img/
        image.png
        ...
    ...
    index.md
  ...
```

# HTML

HTML pages can be developed by creating a folder that includes an `index.md` file containing html.

# Markdown

Github flavor [Markdown](https://github.github.com/gfm/) is used. [Markdown-it](https://github.com/markdown-it/markdown-it) is the parser used
inside of a metalsmith plugin to parse the project's Markdown files.

More information on writing Markdown is included in the project's
[test page](https://github.com/mesosphere/mesosphere-dcos-documentation/blob/master/pages/test/index.md).

# Setting Latest DC/OS Docs Version

To set the latest DC/OS Docs version, set the key `dcosDocsLatest` in the metadata object to the matching docs version folder name. The metadata object is located in `./index.js`.

```
// Metadata
MS.metadata({
  ...
  dcosDocsLatest: '1.10'
})
```

# Front Matter

- `layout` (String) Layout used for page.
- `title` (String) Main page title.
- `navigationTitle` (String) Displayed on navigation menus.
- `menuWeight` (Integer) Controls position on menu. Setting this to -1 will hide from all menus.
- `excerpt` (String) Brief description of page.
- `beta` (Boolean) Beta content.
- `preview` (Boolean) Preview content.
- `experimental` (Boolean) Experimental content.
- `enterprise` (Boolean) Enterprise only content.
- `oss` (Boolean) Open source only content.
- `relatedPages` (String Array) Uses path to related pages and displays on right side bar.
- `pdfToc` (Boolean) Creates a print friendly table of contents of all children pages. This is only shown in the pdf build.
- `pdfConcat` (Boolean) Attaches all children page pdfs to the current page pdf.
- `rss` (Boolean) Generates RSS feed for a page and its child pages on build.

# Shortcode

Shortcodes are a type of syntactic support that allow embedding complex objects using parameterized strings enclosed in square brackets []. For example:

```markdown
# Some Title

[message type="note"]Some Note[/message]

```

The available shortcodes are:

* beta - badge for Beta features
* button - buttons
* enterprise - badge for Enterprise features
* experimental - badge for experimental features
* icon - icons
* image - images
* message - typed messages
* ngindox - ngindox API renderer
* oss - badge for open source features
* preview - badge for preview features
* swagger - swagger API renderer
* switch - render alternative code or OS code fragments in tabs
* tooltip - tooltips

Examples are available in the [test page](https://github.com/mesosphere/dcos-docs-site/blob/master/pages/test/index.md).

**Note:** Do not use any shortcodes in image ALT text and link text square brackets as they are intercepted by the shortcode processor.

## Shortcode implementation

All shortcodes are implemented in `./shortcodes/index.js`.

They are expressed as functions which take two arguments.

- `buf` (String)

Content between the shortcode tags.

- `opts` (Object)

Attributes declared on shortcode tags.

## Example Creating

```javascript
const shortcodes = {
  'message': (buf, opts) => {
    return sanitize(`
      <div class="message message--${opts.type}">${buf}</div>
    `)
  },
  ...
}
```

# API

API HTML is built before the main site build. SwaggerUI and Ngindox config files
are parsed and used to build raw html inside of their own build folders
`build-swagger` and `build-ngindox`.

After API config files are parsed and produce raw html, the main site build
process includes the relative html files where shortcode is written.

Examples on writing API shortcode are included in the project's
[test page](https://github.com/mesosphere/dcos-docs-site/blob/master/pages/test/index.md).

# PDF

PDF files are rendered by building the site with Metalsmith using the `pdf`
environment. [Wkhtmltopdf](https://wkhtmltopdf.org/) is then used on all html inside
of the `build` folder and builds a pdf for each page in the `build-pdf` folder.

# RSS

A page containing the front matter `rss: true` will build a RSS feed at during
the main build process with a Metalsmith plugin. The feed will contain all
child pages.