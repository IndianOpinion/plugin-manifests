# Indian Opinion plugin manifests

Manifests that publish the Indian Opinion MCP server to AI client marketplaces and plugin directories.

- Server: https://indianopinion.org/mcp (Streamable HTTP)
- Source: https://github.com/IndianOpinion/mcp (MIT)
- Publisher: Indian Opinion, ashin@indianopinion.org
- Official registry id: org.indianopinion/news

## Layout

- `plugins/indian-opinion/` - Agent Plugins 1.0.0 package (`plugin.json` and `mcp.json`) for Cursor and other clients that support the open standard.
- `claude-code/` - Claude Code plugin marketplace (`.claude-plugin/marketplace.json`) with the Indian Opinion plugin under `plugins/indian-opinion/`.
- `goose/recipes/` - goose recipe that adds the server as a `streamable_http` extension.

## Notes

Public tools need no credentials; account tools take a bearer token the user obtains themselves. No secrets belong in this repository.
