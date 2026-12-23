# frozen_string_literal: true

source "https://rubygems.org", cooldown: 10
git_source(:github) { |repo| "https://github.com/#{repo}.git" }

ruby "3.3.14"

gem "rails", "6.1.7.9"

# Bundle edge Rails instead: gem 'rails', github: 'rails/rails'
gem "coffee-rails"
gem "dogstatsd-ruby", require: "datadog/statsd" # send metrics to datadog agent
# Use postgresql as the database for Active Record
gem "pg"
# Use Puma as the app server
gem "puma", "~> 5.6"
# Use SCSS for stylesheets
gem "sass-rails", "~> 5.0"
# Use Uglifier as compressor for JavaScript assets
gem "uglifier", ">= 1.3.0"
# See https://github.com/rails/execjs#readme for more supported runtimes
# gem 'mini_racer', platforms: :ruby

# Turbolinks makes navigating your web application faster. Read more: https://github.com/turbolinks/turbolinks
# gem 'turbolinks', '~> 5'
# Build JSON APIs with ease. Read more: https://github.com/rails/jbuilder
gem "jbuilder", "~> 2.5"
# Use Redis adapter to run Action Cable in production
# gem 'redis', '~> 4.0'
# Use ActiveModel has_secure_password
# gem 'bcrypt', '~> 3.1.7'

# Use ActiveStorage variant
# gem 'mini_magick', '~> 4.8'

# Use Capistrano for deployment
# gem 'capistrano-rails', group: :development

# Reduces boot times through caching; required in config/boot.rb
# gem 'bootsnap', '>= 1.1.0', require: false

gem "activeadmin" # manage models
gem "active_admin_datetimepicker"
gem "acts_as_list" # order Project#stages
gem "lograge"
# Prompts for and logs a justification when a production Rails console starts.
gem "console_justification", git: "https://github.com/artsy/console_justification.git", branch: "main"
gem "octokit", "~> 4.0" # talk to github api
gem "redis" # actioncable adapter
gem "releasecop", ">= 0.0.17" # compare release stages
gem "semantic"
gem "sentry-ruby"
gem "sentry-rails"

group :development, :test do
  # Call 'byebug' anywhere in the code to stop execution and get a debugger console
  gem "byebug", platforms: %i[mri mingw x64_mingw]
  gem "rspec-rails" # tests!
  gem "standard"
end

group :development do
  # Access an interactive console on exception pages or by calling 'console' anywhere in the code.
  gem "listen"
  gem "web-console", ">= 3.3.0"
end

group :test do
  gem "capybara" # feature specs
  gem "webmock" # stub HTTP requests
end

# Windows does not include zoneinfo files, so bundle the tzinfo-data gem
gem "tzinfo-data", platforms: %i[mingw mswin x64_mingw jruby]

gem "webpacker", "~> 5.4"

gem "fugit"
