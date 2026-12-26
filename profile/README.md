Find the product decisions a request leaves open, and get them answered before your coding agent builds.

Your agent drafts the change as an `intent.md` in your repository, in the open
[IntentSpec](https://intentspec.org) format, and lists each open product choice with a
recommendation and the alternative. A preflight check with no model call reports the draft as not
ready while a choice is open. Answer a choice yourself, or send it to the person who knows. It
starts locally, with no signup and no API key.

### Start here

| You want to | Start with |
| --- | --- |
| Use it in Claude Code, Grok Build (formerly Cursor), Google Antigravity or GitHub Copilot | [claude-plugin](https://github.com/pathmodeio/claude-plugin) |
| Use another MCP client, such as Codex, OpenCode, Kiro, or Claude Desktop | [mcp-server](https://github.com/pathmodeio/mcp-server) |
| Send an open choice to a colleague | [Hand off an open choice](https://github.com/pathmodeio/mcp-server/blob/main/packages/mcp-server/README.md#hand-off-an-open-choice-from-a-keyless-session) |
| Check an `intent.md` you already have | `npx -y @pathmode/cli preflight` ([CLI on npm](https://www.npmjs.com/package/@pathmode/cli)) |
| Try the check in your browser | [preflight.pathmode.io](https://preflight.pathmode.io) |
| Validate `intent.md` in CI | [validate-intentspec-action](https://github.com/pathmodeio/validate-intentspec-action) |
| Implement the format, or propose a change to it | [intentspec](https://github.com/pathmodeio/intentspec) |
| Call the REST API directly | [pathmode.io/developers](https://pathmode.io/developers) |
| See it work on realistic code | [fieldnote](https://github.com/pathmodeio/fieldnote) and [one recorded run](https://github.com/pathmodeio/fieldnote/blob/run-4/fn-412-keyless-proposal/RUN.md) |

Using OpenSpec? [pathmode-intent](https://github.com/pathmodeio/pathmode-intent) is an experimental
schema that puts `intent.md` in front of the proposal, and the CLI's `preflight` also grades an
OpenSpec change.

### When someone else decides

Some choices are not yours to make. When a colleague has to decide, the agent asks before anything
is sent. Sending the question takes one browser approval, which connects the repository to a free
Pathmode workspace. Your colleague gets a link and can answer without signing in.

An answer from someone without an account is marked as not verified, and it is applied only after a
workspace member chooses to use it. An answer never authorizes a build on its own. The agreed
`intent.md` stays beside the code and the review history stays in the workspace, so later builds
start from what was decided.

### Three names, one check

`/preflight` is what you type in Claude Code's chat. `check_intent_readiness` is the MCP tool
your agent calls on its own. `npx @pathmode/cli preflight` runs in a terminal or in CI. All three
grade with the same code and return the same verdict. A pass means the spec is complete enough to
build from, not that the decision is right, and an open product choice blocks it until a person
decides.

### How the pieces fit

```
IntentSpec            open product-intent format
└── intent.md         the file your repository owns
    ├── preflight     six fixed checks, no model call: plugin, MCP server, CLI
    └── Pathmode      a question sent to the person who knows, their answer, the review history
```

### Privacy

Without an API key nothing leaves your machine: the CLI's `preflight` and `validate`, and the MCP
server in keyless mode, make no network request. Sending a question to a colleague uploads the
draft and your original request, and only after you approve it in the browser. What a connected
workspace receives is in the [privacy policy](https://pathmode.io/privacy).
