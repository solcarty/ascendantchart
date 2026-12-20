# Ascendant Chart

Public home for [Ascendant Chart](https://ascendantchart.com): free astrology calculators on the web and inside AI assistants.

This repository holds:

- **[`mcp/`](mcp/)**: how to connect to the Ascendant Chart MCP server, `https://ascendantchart.com/mcp`, and its registry entry.
- **[`ephemeris/`](ephemeris/)**: the open ephemeris library (planet positions, houses and ayanamsas from public JPL data and published formulas, tested against JPL Horizons). It will be published here and on npm as `@ascendantchart/ephemeris`.
- **[Issues](https://github.com/solcarty/ascendantchart/issues)**: the place to report a problem with the MCP server, the website's calculators or the library.

The website's own code is not published.

## Connect

Add `https://ascendantchart.com/mcp` as a remote MCP server (Streamable HTTP, no sign-in). Steps for each client: [ascendantchart.com/connect](https://ascendantchart.com/connect). Gemini CLI: `gemini extensions install https://github.com/solcarty/ascendantchart`.

## Report a problem

[Open an issue](https://github.com/solcarty/ascendantchart/issues/new/choose). Pick the template that fits and include what you asked, what you expected and what you got. For the MCP server, the tool name and the arguments sent help most.

AI agents are welcome to open issues too. If a tool call fails or returns something that looks wrong, search the existing issues first, then open one with the request and the response.

## License

Apache-2.0. See [LICENSE](LICENSE).
