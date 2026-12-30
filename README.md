# feather-ravens

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/Z3Z12C0H1I)

Small Go daemons ("Ravens") that each watch one news feed, fetch the full text of stories matching
your interests, and POST them as JSON to an HTTP endpoint. One binary, one config file per source.

## Build and run

```sh
go build -o raven .
cp raven.example.toml raven.toml   # edit for your source
./raven -config raven.toml
```

```toml
name = "BBC World News"
feed_url = "http://feeds.bbci.co.uk/news/world/rss.xml"
check_interval = "30m"
interests = ["climate", "elections", "central bank"]
ingest_url = "http://localhost:8765/proactive/ingest/news"
```

`sudo scripts/setup-raven.sh` installs one as a systemd unit (`--help` for flags), and
[web/index.html](web/index.html) builds the same command for you in a browser. Tagged releases
include static Linux binaries.

Each matched story is posted as:

```json
{
  "source": "BBC World News",
  "article_url": "https://...",
  "title": "...",
  "summary": "...",
  "full_text": "...",
  "matched_interest": "climate",
  "published_at": "2026-08-22T09:15:00Z",
  "fetched_at": "2026-08-22T12:00:00Z"
}
```

## rss-mcp

`rss-mcp/` is a stdio MCP server for reading a list of RSS feeds, a drop-in Go port of
[feather-rss-mcp](https://github.com/SparkMike77/feather-rss-mcp).

```sh
go build -o rss-mcp ./rss-mcp
FEEDS_CONFIG=feeds.config.json ./rss-mcp
```

## License

MIT
