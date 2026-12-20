# Installing the Ascendant Chart MCP server

Nothing to install or build: the server is hosted. Add this remote server to the client's MCP settings.

```json
{
  "mcpServers": {
    "ascendantchart": {
      "type": "streamableHttp",
      "url": "https://ascendantchart.com/mcp"
    }
  }
}
```

No API key or sign-in is needed. To check it works, ask for a birth chart, for example: "What is my rising sign if I was born on 14 March 1990 at 6:20 am in Toronto?"

Problems: https://github.com/solcarty/ascendantchart/issues
