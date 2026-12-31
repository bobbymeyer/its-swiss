# install

The generator fills the four slots an application owns:

| It writes | Which is |
| --- | --- |
| `app/assets/stylesheets/theme.css` | The accent, the typeface, the value scale, the field count, the baseline |
| `app/views/layouts/application.html.erb` | A nested layout inside the shell — no `layout` line on any controller |
| A route for the specimen | Development only; skipped if already mounted |

Everything else is a gem dependency: Propshaft finds the stylesheets, and the
engine pins its own JavaScript, so upgrading the gem is enough.
