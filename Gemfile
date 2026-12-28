# frozen_string_literal: true

source 'https://rubygems.org'

gemspec

group :development, :test do
  gem 'byebug', '>= 12.0', '< 14'
  gem 'irb', '~> 1.16'
  gem 'readline'

  gem 'cuprum-cli', '~> 0.2'

  gem 'rspec', '~> 3.13'
  gem 'rspec-sleeping_king_studios', '~> 2.8', '>= 2.8.4'

  gem 'rubocop',       '~> 1.93'
  gem 'rubocop-rspec', '~> 3.11'

  gem 'simplecov', '~> 1.3'
end

group :docs do
  gem 'bigdecimal', '~> 4.1'
  gem 'jekyll', '~> 4.3'
  gem 'jekyll-theme-dinky', '~> 0.2'
  gem 'logger', '~> 1.7'

  if RUBY_VERSION >= '4.1'
    gem 'eventmachine', git: 'https://github.com/eventmachine/eventmachine'
  end

  # Use Kramdown to parse GFM-dialect Markdown.
  gem 'kramdown-parser-gfm', '~> 1.1'

  gem 'sleeping_king_studios-docs', '~> 0.3'

  # Use Webrick as local content server.
  gem 'webrick', '~> 1.8'

  gem 'yard', '~> 0.9', require: false
end
