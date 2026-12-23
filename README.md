# Tenderline.uk AI integrations

Tenderline.uk is a UK procurement intelligence company, operated by Vivid Analytics Ltd. Connect your assistant to official UK public procurement intelligence and use the included workflows for tender discovery, bid qualification, buyer research and competitor analysis.

## Connect your MCP client

Server: `https://mcp.tenderline.uk/mcp`

Transport: Streamable HTTP. Authentication: OAuth. Sign in with your own Tenderline.uk account and approve the requested access. See the [AI assistant guide](https://tenderline.uk/ai-assistant) for supported clients.

## Claude plugin

The `tenderline/` plugin bundles the remote connector and four editable procurement skills. To install in Claude Code, clone the repository if it contains the plugin tree, or download and extract the published client bundle. Add the local directory containing `.claude-plugin/marketplace.json` as a plugin marketplace, then install `tenderline@tenderline`. In Claude Code, use `/mcp` to authenticate.

Alternatively, add the connector directly using:

```sh
claude mcp add --transport http --scope user tenderline https://mcp.tenderline.uk/mcp
```

Use one connection per client.

## Custom integrations

The editable skill instructions and client configurations are intended for adaptation. You can use them with your own MCP-compatible application or customise the workflows for your business. No server implementation or database is included. Calls use the hosted Tenderline.uk service and remain subject to account permissions, plan, usage limits and service terms.

- [Product and documentation](https://tenderline.uk/ai-assistant)
- [Privacy](https://tenderline.uk/privacy)
- [Terms](https://tenderline.uk/legal)
- [Support and security reports](https://tenderline.uk/contact)

Please do not post credentials, private procurement workspace data, or security findings in public issues.

## License

The client configuration, skill instructions and documentation in this repository are MIT-licensed. The Tenderline.uk name and logo are not licensed for reuse as another product's branding. This license does not grant access to the hosted service or rights to its backend or data.
