Junmin Zhu's academic homepage, built with Jekyll and AcademicPages.

## Local development

Use Ruby 3.3 (the macOS system Ruby 2.6 is too old for the locked dependencies).
With Homebrew Ruby, first run `export PATH="/opt/homebrew/opt/ruby@3.3/bin:$PATH"`.

```sh
export LANG=en_US.UTF-8
export LC_ALL=en_US.UTF-8
gem install bundler -v 2.2.32
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve --config _config.yml,_config.dev.yml
```

Open <http://localhost:4000>. The development configuration uses local asset
URLs and disables analytics. Restart the server after changing configuration.

## Build

```sh
bundle exec jekyll build --safe
```

The generated site is written to `_site/`. Main homepage content lives in
`_pages/about.md`, including the personal introduction, research summary, and
education. Experience, awards, and vulnerability disclosures are in
`_pages/experience.md`; media coverage and blog links are in `_pages/media.md`.
The former `/research/` URL redirects to the homepage.
Publications are listed in `_pages/publications.md` from `_publications/`.
Top navigation links are configured in `_data/navigation.yml`.
