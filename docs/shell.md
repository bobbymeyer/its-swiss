# the shell

`layouts/its_swiss/shell` carries the view-transition opt-in, the stylesheets
in layer order, a skip link, and the slots. All optional:

| Slot | Is |
| --- | --- |
| `:title` | The page's title; falls back to the application's name |
| `:head` | Anything else belonging in `<head>` |
| `:mark` | The wordmark. No mark and no nav means no masthead at all |
| `:nav` | The destinations |
| `:subnav` | A second layer, inside the one you are in |
| `:main_class` | What the page's main region is, if it is a grid |
| `:footer` | Whatever belongs after the page |

It stops there. A page layout beyond the shell is the application's, for the
same reason its grid is.
