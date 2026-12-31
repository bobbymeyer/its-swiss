# helpers

| Helper | Does |
| --- | --- |
| `its_swiss_form_with` | The form builder |
| `its_swiss_stylesheet_tags` | The seven stylesheets, in layer order |
| `its_swiss_page_numbers` | Page numbers for pagination |
| `its_swiss_application_name` | The application's name |
| `its_swiss_face`, `its_swiss_typeface` | The typeface slots |
| `page_head`, `page_sections` | Page head and section destinations |
| `nav_link_to`, `nav_menu` | Navigation |
| `search_form`, `filter_register` | Filter bars |
| `copy_button` | A value that copies itself |
| `explain` | An explanatory note |

Partials: `its_swiss/shared/masthead`, `flash`, `errors`, `pagination`.

## form builder

`its_swiss_form_with` adds `field`, `select`, `collection_select`,
`check_box`, `radio_button`, `text_area` and `submit`, each rendering its own
label, hint and error, wired with `aria-describedby`.
