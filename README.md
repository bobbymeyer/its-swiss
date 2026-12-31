# its-swiss

sensible Swiss defaults for Rails

Tokens, reset, typography, grid primitives and components in the spirit of the
International Typographic Style, as plain CSS plus a Rails engine that ships
it. Monochrome by default: the value scale does the work, and the one accent
is the consuming application's to set.

[**Specimen →**](https://bobbymeyer.github.io/its-swiss/) — every component,
the type scale, the value scale and the grid primitives, rendered by the
library and published from this repository.

## quickstart

```ruby
# Gemfile
gem "its-swiss", github: "bobbymeyer/its-swiss"
```

```sh
bundle install
bin/rails generate its_swiss:install
```

## docs

- [install](docs/install.md)
- [the shell](docs/shell.md)
- [tokens](docs/tokens.md)
- [components](docs/components.md)
- [helpers](docs/helpers.md)
- [JavaScript](docs/javascript.md)
- [the cascade](docs/cascade.md)
- [tech](docs/tech.md)
