# Changelog

## 0.4.0 (2026-12-07)

### Changes

- MCP server: `https://mcp.zernio.com/v2/mcp` (Zernio API v2). `https://mcp.zernio.com/mcp` still serves v1 and becomes v2 on March 7, 2027
- Skill `fix-conversion-tracking`: names API v2 operations and routes; the proxy check stays on v1 until it has a v2 operation

## 0.3.0 (2026-11-22)

### Features

- Skill `fix-conversion-tracking`: two new steps, serve the tag from the site's own domain and load the pixels behind the cookie banner, plus Snapchat and OpenAI Ads connections

### Fixes

- Platform count: 18 platforms

## 0.2.0 (2026-11-22)

### Features

- Skill `fix-conversion-tracking`: scan a site with the Conversion Leak Report, install the Zernio site tag, forward its conversions server-side, verify the events and rescan

## 0.1.0 (2026-04-08)

### Features

- Initial release
- MCP server integration via `zernio-sdk[mcp]`
- Agent skills: Zernio API reference and social media API best practices
