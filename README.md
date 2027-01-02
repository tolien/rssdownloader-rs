# rssdownloader-rs
![Rust](https://github.com/tolien/rssdownloader-rs/workflows/Rust/badge.svg)
[![Coverage Status](https://coveralls.io/repos/github/tolien/rssdownloader-rs/badge.svg?branch=master)](https://coveralls.io/github/tolien/rssdownloader-rs?branch=master)

A Rust-based RSS feed parser

## Configuration

A configuration file is expected. This should be *config.toml*
within a directory called .rssdownloader-rs in your home directory, i.e.:

* $HOME/.rssdownloader-rs/config.toml on Linux/macOS
* %USERPROFILE%\\.rssdownloader-rs\config.toml on Windows

An example config file would look like this:

```toml
download_dir = "/opt/podcasts"
refresh_interval_mins = 30

[feeds]
  [feeds.feed_name]
  feedurl = "http://url.to.podcast/stuff_and_things.html"
  download_regex_list = [
    '.'
  ]

  [feeds.news]
  feedurl = "https://example.com/news.xml"
  download_dir = "/opt/podcasts/news"
  download_regex_list = ['.']
```

This scans both feeds every 30 minutes. Matches from `feed_name` go to the required global
`download_dir` (`/opt/podcasts`). The optional `download_dir` in `[feeds.news]` overrides it
for that feed only. Use a non-empty string for each directory. Relative paths are resolved
from the working directory, not appended to the global path. Missing directories are
created on download.

If refresh_interval_mins is not set, the default is 12 hours.

Additionally, you can add these options for a feed to simplify your download regexes:

* feed_regex - items which don't match this should be skipped regardless of if they match a download regex, e.g. if the 
feed offers different resolution versions of videos you might want to select only the 1080p version
with this
* feed_skip_regex in a feed - regex for a feed for items which should be skipped

## Execution
Either clone this repository and run directly from the checkout with

    cargo run --release

or build a binary (eventually releases will provide a compiled binary) with

    cargo build --release

and place the binary (which will be target/release/rssdownloader-rs) wherever you'd like before running it with

    ./rssdownloader-rs
