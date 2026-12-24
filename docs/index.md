---
---

# Cuprum

Cuprum implements the Command pattern for Ruby.

## Documentation

{% include pages/index-versions.md %}

## Getting Started

Add the gem to your `Gemfile` or `gemspec`:

```ruby
gem 'cuprum'
```

Require `Cuprum` in your code:

```ruby
require 'cuprum'
```

To ensure that error message definitions are loaded, call the `Cuprum` initializer in the entry point to your application. This can be a `bin` script, a `config/application.rb` file, a `spec_helper.rb`, and so on.

```ruby
Cuprum.initializer.call
```

Alternatively, if you are writing shared code that requires `Cuprum`, or that itself needs to load content *exactly once* but not *when the library is loaded*, you can define an initializer for your own library and call the `Cuprum` initializer inside it. See the documentation for <a href="https://www.sleepingkingstudios.com/sleeping_king_studios-tools/initializer" target="_blank">SleepingKingStudios::Tools</a> for more information.

## Reference

Cuprum defines the following core components:

- **[Commands](./commands)**
  <br>
  A functional object that responds to `#call` and returns a `Cuprum::Result`.
- **[Results](./results)**
  <br>
  An immutable data object representing the result of a called `Cuprum::Command`. Each `Result` has a `#status` (either `:success` or `:failure`), and may have a `#value`, an `#error`, or both.
- **[Errors](./errors)**
  <br>
  An object representing the failure state of a command.
- **[Factories](./factories)**
  <br>
  Provides a DSL to build commands with shared configuration or context.
- **[Matchers](./matchers)**
  <br>
  Define handling for results based on `#status`, `#error`, and `#value`.

For a full list of defined classes and objects, see [Reference](./reference).
