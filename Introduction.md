## Table of Contents in left sidebar

- The markdown headers (`#`,`##`,`###`,`####`,`#####`,`######`) in the page content are displayed there.

- Indicates the readable characters contained in the header.
  1. Remove properties.
  1. Remove `[[` and `]]]` if they are enclosed in `[` and `]]` anywhere in the string.
  1. Remove `[` and `]`, if there is a link of the form `[]()` anywhere in the string, remove `[` and `]`.
  1. If the number of characters exceeds 200, omit the rest.
  1. Remove markdowns for the image.
  1. Remove strings matching the list in the plugin configuration using regular expressions.

- Note:
  1. The table of contents does not work in Journals. Dates it is being read at the time is displayed.
     > A table of contents works for journal single pages.

- Tip:
  1. Ctrl-click to block-zoom (or open single journal)
  1. Shift-click to open in sidebar

- Customise its style
  - CSS sample:
    ```CSS
    #lse-toc-content {
      &>h2 {
        color: red;
      }
      &>h3 {
        color: green;
      }
    }
    ```
  - Base code: https://github.com/YU000jp/logseq-plugin-left-sidebar-enhance/blob/main/src/page-outline/toc.css
  - CSS may not be applied depending on the level of detail. In such cases, `!important` should be added at the end.
