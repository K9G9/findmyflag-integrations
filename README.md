# FindMyFlag — Flag Identification MCP

FindMyFlag is a free visual flag identification tool and reverse
flag image search engine for identifying unknown flags from
photographs, screenshots, illustrations and historical scans.

It searches modern, historical, maritime, military, regional
and organizational flag reference collections and returns ranked
visual matches with original source references.

**Website:** https://findmyflag.com

**Integration documentation:**
https://findmyflag.com/how-it-works#ai-integrations

## Public MCP server

FindMyFlag provides a public flag identification API through
the Model Context Protocol (MCP), allowing compatible AI assistants
and applications to perform specialized visual flag searches.

| Property | Value |
|---|---|
| Endpoint | https://mcp.findmyflag.com/mcp |
| Transport | Streamable HTTP |
| Authentication | None required |
| Tool | identify_flag_from_image |
| Input | Image file or HTTPS image URL |
| Default results | 10 |
| Maximum results | 20 |
| Output | Ranked matches, similarity scores and source references |
| Access | Free, subject to rate limits |

No API key or account registration is required for MCP access.

## Gemini CLI

Install the FindMyFlag extension:

    gemini extensions install https://github.com/K9G9/findmyflag-integrations

## Claude Code

Add FindMyFlag as a remote MCP server:

    claude mcp add --transport http findmyflag https://mcp.findmyflag.com/mcp

A project-level configuration is also included in `.mcp.json`.

## Claude

Where custom remote connectors are supported, add the following
MCP endpoint:

    https://mcp.findmyflag.com/mcp

Availability depends on the client and subscription.

## VS Code and GitHub Copilot

Copy the included `.vscode/mcp.json` configuration into your
workspace, or merge the FindMyFlag server into your existing
MCP configuration.

## Cursor

Copy or merge the included `.cursor/mcp.json` configuration
into your project MCP settings.

## ChatGPT

FindMyFlag is available through the ChatGPT plugin directory.
Search for FindMyFlag and connect the integration.

## Other MCP clients

Any compatible client supporting remote Streamable HTTP MCP
servers can attempt to connect using the public endpoint.

Client compatibility and image input support may vary.

## Example prompts

- What flag is this?
- Identify this historical flag from its photograph.
- Find the shipping company associated with this house flag.
- Identify this unknown military flag and provide original sources.
- Search Flags of the World visually using this image.

## Reference collections

FindMyFlag searches multiple flag reference collections,
including Flags of the World (FOTW), digitized historical
flag books and maritime house flag collections.

Current collections and source attribution:

https://findmyflag.com/library

https://findmyflag.com/sources

## Result interpretation

FindMyFlag returns candidate matches ranked by visual similarity.
Similarity scores are not probabilities of correct identification.

Always verify the candidate against the original source,
particularly when researching historical or obscure flags.

## Privacy and support

- Privacy: https://findmyflag.com/privacy
- Terms: https://findmyflag.com/terms
- Contact: https://findmyflag.com/contact
- Changelog: https://findmyflag.com/changelog

## About this repository

This repository contains public client integration configurations.
The FindMyFlag search engine is hosted independently.

No local server, dependencies or API credentials are required
to use the remote MCP integration.

FindMyFlag is developed by Kenny Ytrup, founder of FlagGeek.

https://flaggeek.net
