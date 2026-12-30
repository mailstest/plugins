# mailstest plugins for coding agents

[mailstest](https://docs.mailstest.com) catches the email your app sends, so a
test or an agent can read it. Mail sent to mailstest is captured and never
delivered anywhere.

The `mailstest` plugin gives Claude Code two things:

- **the connection** to the mailstest MCP server, with the API key taken from
  your environment;
- **a skill**, `test-app-emails`: how to wait for an email, read it, check its
  facts, and write a Playwright test that does the same.

It runs nothing on your machine, and it grants itself no permission: Claude
Code asks you about its tools as it does about any other. The API key opens
your whole mailstest workspace, deleting an inbox included.

## Install

You need a mailstest inbox and an API key, both in `.env.mailstest`: steps 1 to
3 of the [Quickstart](https://docs.mailstest.com/#settings) make that file. In
your project's directory:

```sh
claude mcp remove mailstest --scope local
claude plugin marketplace add mailstest/plugins
claude plugin install mailstest@mailstest --scope local
```

The first command removes a connection you added by hand earlier; if there is
none, it says so, and you go on. Keep `--scope local` in it: without it, the
command may remove the entry of a `.mcp.json` your team shares.

The plugin is installed for you alone, in this project.

## Give it the key

Load the key into the terminal and start Claude Code there:

```sh
set -a; . ./.env.mailstest; set +a
claude --continue
```

`--continue` goes on with your last conversation in this directory; without it,
a new one starts. Never paste the key into the chat: the plugin takes it from
the environment alone.

- **The server refuses with `401`.** Claude Code started without
  `MAILSTEST_API_KEY`, or the key is revoked.
- **The agent sees another workspace's inboxes.** A connection added by hand is
  still there. It wins over the plugin and keeps the key it was added with,
  whatever your environment holds. Remove it with the first command above, and
  restart Claude Code.

## Update

A new version reaches you when you ask for it:

```sh
claude plugin marketplace update mailstest
claude plugin update mailstest@mailstest --scope local
```

Then restart Claude Code.

## Turn it off

```sh
claude plugin disable mailstest@mailstest --scope local
```

`claude plugin uninstall mailstest@mailstest --scope local` removes it.

## License and source

MIT. This repository is a one-way copy: each version is exported from
mailstest's own source. Issues are welcome here, and pull requests are not
merged.
