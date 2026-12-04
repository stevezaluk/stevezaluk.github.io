source "https://rubygems.org"

# Local preview only -- GitHub Pages builds the site itself.
# Mirrors the GitHub Pages stack (Jekyll 3.10 + kramdown GFM). The `github-pages`
# meta-gem is not used because its commonmarker dependency does not support Ruby 4.
# Run locally with: bundle exec jekyll serve
gem "jekyll", "~> 3.10"
gem "kramdown-parser-gfm"

group :jekyll_plugins do
  gem "jekyll-remote-theme"
  gem "jekyll-feed"
  gem "jekyll-seo-tag"
  # Runtime dependency of no-style-please. GitHub Pages does not run it, so
  # LaTeX will NOT render on the live site -- this only satisfies local builds.
  gem "jektex"
end

# Windows and JRuby does not include zoneinfo files, so bundle the tzinfo-data gem
# and associated library.
platforms :mingw, :x64_mingw, :mswin, :jruby do
  gem "tzinfo", ">= 1", "< 3"
  gem "tzinfo-data"
end

# Performance-booster for watching directories on Windows
gem "wdm", "~> 0.1", :platforms => [:mingw, :x64_mingw, :mswin]

# Lock `http_parser.rb` gem to `v0.6.x` on JRuby builds since newer versions of the gem
# do not have a Java counterpart.
gem "http_parser.rb", "~> 0.6.0", :platforms => [:jruby]

# Required for `jekyll serve` on Ruby >= 3.0
gem "webrick"

# Gems removed from Ruby's default set (>= 3.4) that the GitHub Pages
# Jekyll stack still requires when building locally.
gem "base64"
gem "bigdecimal"
gem "csv"
gem "logger"
gem "ostruct"
gem "rexml"
