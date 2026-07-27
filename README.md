# git-practice

## Supersimple MCP connector

`.mcp.json` registers the [Supersimple](https://docs.supersimple.io/integrations/mcp-server)
MCP server for every Claude Code session opened on this repo.

- Endpoint: `https://app.supersimple.io/mcp`
- Transport: streamable HTTP
- Auth: OAuth (browser sign-in on first use)

### First run

Project-scoped servers need a one-time trust approval. Start `claude` in this
repo and accept the prompt, then authenticate:

```sh
claude        # approve the project MCP server when asked
/mcp          # select supersimple -> Authenticate, finish sign-in in the browser
```

### Headless / token auth

The OAuth flow needs a browser, so non-interactive environments should use an
API token instead. Generate one in Supersimple under Account settings ->
Developers, then pass it as a header:

```sh
claude mcp add --transport http supersimple https://app.supersimple.io/mcp \
  --header "Authorization: Token $SUPERSIMPLE_TOKEN"
```

Keep the token out of version control — read it from the environment, and
revoke it from Account settings if it leaks.

### Enabling it everywhere, not just this repo

`.mcp.json` only covers this repo. For the connector to load in every project
on your machine, add it at user scope from your own terminal:

```sh
claude mcp add -s user --transport http supersimple https://app.supersimple.io/mcp
```
