# Zernio Plugin for Cursor

The Zernio plugin for [Cursor](https://cursor.com) connects Cursor to our API via MCP for social publishing, inbox, ads, conversion tracking and white-label creator campaigns.

## What's Included

- **MCP Server** - Full access to the [Zernio API](https://docs.zernio.com) for scheduling posts, managing accounts, uploading media, running ads, managing contacts, running white-label creator campaigns ([guide](https://docs.zernio.com/guides/creator-campaigns-in-your-product)), and more across 18 platforms
- **Skill `fix-conversion-tracking`** - Takes a site from a leaking [Conversion Leak Report](https://is-bleeding.com) to server-side verified: scan, install the Zernio site tag, serve it from the site's domain, forward to each ad network, load the pixels behind the cookie banner, verify, rescan

## Prerequisites

- A [Zernio API key](https://zernio.com) (free tier available)
- Set `ZERNIO_API_KEY` in your environment
- Python 3.10+ (for the MCP server via `uvx`)

## Links

- [Zernio Documentation](https://docs.zernio.com)
- [Zernio Python SDK](https://github.com/zernio-dev/zernio-python)
- [Zernio Dashboard](https://zernio.com/dashboard)

## License

Apache-2.0
