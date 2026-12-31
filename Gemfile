source "https://rubygems.org"

gemspec

gem "rails", "~> 8.1"
gem "rake"
gem "sqlite3", ">= 2.1"
# json 3.0.0 (7 September 2026) changed the signature of JSON.parse, and
# Active Support 8.1.3.1 calls it the old way when it reads a signed cookie
# — so the session, and with it the flash, raise on every request. The lock
# is not committed here, so CI resolves the newest json and found it first.
# Below 3 until a Rails that takes it; the gem itself does not depend on json.
gem "json", "< 3"

group :development, :test do
  gem "rubocop-rails-omakase", require: false
  # From git until a release carries 0a1a87b: Chrome 158+ rejects the '*'
  # origin 3.40.0 clears storage with, and every system test errors in reset!.
  # Back to the gem once 3.41 is out.
  gem "capybara", github: "teamcapybara/capybara", ref: "0a1a87bbcee0b1380e3aa547cabc062e35946fdb"
  gem "puma", ">= 5.0"
  gem "selenium-webdriver"
end
