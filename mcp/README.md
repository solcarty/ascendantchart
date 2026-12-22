# Ascendant Chart MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-solcarty-ascendantchart-c445924e/badge.svg)](https://www.tensorblock.co/mcp/servers/github-solcarty-ascendantchart-c445924e)

| | |
|---|---|
| Endpoint | `https://ascendantchart.com/mcp` |
| Transport | Streamable HTTP |
| Sign-in | None |
| Registry name | `io.github.solcarty/ascendantchart` ([Official MCP Registry](https://registry.modelcontextprotocol.io)) |

Three read-only tools run the calculators on ascendantchart.com: birth chart and rising sign, transits, synastry, Vedic charts, solar and lunar returns, astrocartography, horary and more.

| Tool | What it does |
|---|---|
| `search` | Finds the right calculator page for a question. |
| `list_site_tools` | Lists every calculator with its slug and the inputs it needs. |
| `run_site_tool` | Runs a calculator. Each result includes `tool_url`, a link that opens the same result on ascendantchart.com. |

## Connect

Add `https://ascendantchart.com/mcp` as a remote (custom) connector in any client that supports Streamable HTTP. Step-by-step instructions for each client are at [ascendantchart.com/connect](https://ascendantchart.com/connect).

## Problems

If a call fails or a result looks wrong, [open an issue](https://github.com/solcarty/ascendantchart/issues/new?template=mcp-problem.yml) with the tool name, the arguments and the response. Agents may file these directly.

[`server.json`](server.json) is the entry published to the Official MCP Registry.
