# mailstest plugins for coding agents

[mailstest](https://docs.mailstest.com) catches the email your app sends, so a
test or an agent can read it. Mail sent to mailstest is captured and never
delivered anywhere.

The `mailstest` plugin gives Claude Code, Codex and Cursor's terminal client two
things:

- **the connection** to the mailstest MCP server, with the API key taken from
  your environment;
- **a skill**, `test-app-emails`: how to wait for an email, read it, check its
  facts, and write a Playwright test that does the same.

The Cursor editor takes [the two apart](#the-cursor-editor).

The plugin runs nothing on your machine, and it grants itself no permission:
your client asks you about its tools as it does about any other. The API key
opens your whole mailstest workspace, deleting an inbox included.

You need a mailstest inbox and an API key, both in `.env.mailstest`: steps 1 to
3 of the [Quickstart](https://docs.mailstest.com/#settings) make that file.

## Claude Code

### Install

In your project's directory:

```sh
claude mcp remove mailstest --scope local
claude plugin marketplace add mailstest/plugins
claude plugin install mailstest@mailstest --scope local
```

The first command removes a connection you added by hand earlier; if there is
none, it says so, and you go on. Keep `--scope local` in it: without it, the
command may remove the entry of a `.mcp.json` your team shares.

The plugin is installed for you alone, in this project.

### Give it the key

Load the key into the terminal and start Claude Code there:

```sh
set -a; . ./.env.mailstest; set +a
claude --continue
```

`--continue` goes on with your last conversation in this directory; without it,
a new one starts.

### Update

A new version reaches you when you ask for it:

```sh
claude plugin marketplace update mailstest
claude plugin update mailstest@mailstest --scope local
```

Then restart Claude Code.

### Turn it off

```sh
claude plugin disable mailstest@mailstest --scope local
```

`claude plugin uninstall mailstest@mailstest --scope local` removes it.

## Codex

### Install

```sh
codex plugin marketplace add mailstest/plugins
codex plugin add mailstest@mailstest
```

The plugin is installed for you, in every project. It also sets the tool timeout
a wait for an email needs.

If you connected mailstest by hand before, remove that connection: it wins over
the plugin.

```sh
codex mcp remove mailstest
```

### Give it the key

Load the key into the terminal, in your project's directory, and start Codex
there:

```sh
set -a; . ./.env.mailstest; set +a
codex resume --last
```

`codex resume --last` goes on with your last conversation; `codex` starts a new
one.

### Update

```sh
codex plugin marketplace upgrade mailstest
```

It installs the new version too. Then restart Codex.

### Remove

```sh
codex plugin remove mailstest@mailstest
```

Until you run it the plugin stays, even one we no longer offer.

## Cursor in the terminal

Cursor's terminal client is `grok`.

### Install

```sh
grok plugin marketplace add mailstest/plugins
grok plugin install mailstest --trust
```

`--trust` agrees to the installation and allows no tool.

If you connected mailstest by hand before with a `grok` command, remove that
connection: it wins over the plugin.

```sh
grok mcp remove mailstest --scope user
```

Keep `--scope user` in it: without it, the command may remove the entry of a
`.grok/config.toml` your team shares.

### Give it the key

Load the key into the terminal, in your project's directory, and start the
client there:

```sh
set -a; . ./.env.mailstest; set +a
grok -c
```

`grok -c` goes on with your last conversation; `grok` starts a new one.

### Update

```sh
grok plugin marketplace update
grok plugin update mailstest
```

Then restart the client.

### Remove

```sh
grok plugin uninstall mailstest --confirm
```

Until you run it the plugin stays, even one we no longer offer.

## The Cursor editor

The editor does not install this plugin from the repository. Give it the two
parts yourself:

- **The connection:** add it as [the docs](https://docs.mailstest.com/#mcp)
  show for Cursor, and start the editor from a terminal that has the key.
- **The skill:** copy its folder into your project.

```sh
copy=$(mktemp -d)
git clone --depth 1 https://github.com/mailstest/plugins "$copy"
mkdir -p .agents/skills
cp -R "$copy/plugins/mailstest/skills/test-app-emails" .agents/skills/
```

The same commands update the skill. To remove it, delete the folder
`.agents/skills/test-app-emails`.

## When it does not connect

Never paste the key into the chat: the plugin takes it from the environment
alone.

- **The server refuses with `401`, or Codex says that `MAILSTEST_API_KEY` is not
  set.** The client started without the key, or the key is revoked.
- **The agent sees another workspace's inboxes.** A connection added by hand,
  with a key written into it, is still there: it keeps that key, whatever your
  environment holds. Remove it with your client's command above, and restart the
  client. If there is none, the terminal holds another workspace's key.

## License and source

MIT. This repository is a one-way copy: each version is exported from
mailstest's own source. Issues are welcome here, and pull requests are not
merged.
