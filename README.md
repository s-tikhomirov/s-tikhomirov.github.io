# Sergei Tikhomirov

Personal homepage and blog, hosted on GitHub Pages with the Minima 2.5.1 theme.

The site has four public surfaces. Home is a short landing page.
Publications is the paper list.
Talks is media and conference appearances.
Writing is the post list.
`/research-journey/` and `/bio/` are linked from Home.

Live site: https://s-tikhomirov.github.io/

Work tracking: `_tasks/tasks.md`.

## Run locally

Gems install under `$HOME/gems` so they do not mix with apt's `/var/lib/gems`.

Install Ruby (Debian or Ubuntu):

```bash
sudo apt install ruby-full build-essential zlib1g-dev
```

Put this in `~/.bashrc`, then `source ~/.bashrc`:

```bash
export GEM_HOME="$HOME/gems"
export PATH="$HOME/gems/bin:$PATH"
```

In this directory, create a `Gemfile` (gitignored) with:

```ruby
source "https://rubygems.org"
gem "github-pages", group: :jekyll_plugins
```

Then:

```bash
gem install bundler
bundle install
bundle exec jekyll serve --livereload
```

Open http://127.0.0.1:4000/ , http://127.0.0.1:4000/publications/ , http://127.0.0.1:4000/talks/ , and http://127.0.0.1:4000/writing/

## CV commit hook

The CV lives in `cv/` as LaTeX source.
A pre-commit hook rebuilds `assets/Tikhomirov-CV.pdf` when staged changes touch `cv/` source files.

After cloning, install the hook once:

```bash
./cv/install-hooks.sh
```

Needs `make` and `latexmk` (TeX Live) on the PATH.
`make -C cv pdf` rebuilds the PDF by hand.
