# b3u — the b3u.dev grammar compiler in Claude

This plugin connects Claude to [b3u.dev](https://b3u.dev), a service
that compiles grammars written in SGDL (Source Grammar Definition
Language) into a generated parser, compiled grammar binaries and
keyword modules that runtime packages for C++, Python, JavaScript, Rust
and Java can read. With it, Claude can validate a grammar you are
writing, compile it under your b3u.dev account, read the generated
files into your project and fetch the SCB API packages, the per-language
runtimes that read a compiled grammar (SCB: Syntax-Controlled Binary).

## What is in this repository

- `.claude-plugin/plugin.json` — the manifest. It points Claude at the
  remote MCP server `https://mcp.b3u.dev/mcp`. Nothing runs on your
  machine.
- `skills/sgdl-authoring/SKILL.md` — the SGDL authoring rules: the
  shape of a grammar and the ten mistakes that cost a compile.

There is no server code here. The server runs at mcp.b3u.dev and is
operated by BET THREE LLC.

## What the plugin does, sends and fetches

Eight tools, one of which writes. The tools check that b3u.dev is up,
report which account is signed in, validate a grammar (PASS or the
compiler's diagnostics), compile a grammar under a named unit of your
account, read one generated file from the result, hand out a
single-use download link for the whole bundle, and list or link the
per-language SCB API packages.

The plugin sends to b3u.dev only what a tool call carries: the grammar
text Claude passes, a unit name, a bundle id, a member path, a language
name. It fetches results from b3u.dev and from nowhere else. Your
conversation with Claude is never sent.

## Signing in

The first tool call opens a sign-in page at mcp.b3u.dev where you enter
your b3u.dev e-mail and password once; the sign-in lasts 24 hours.
Claude never sees the password, and no tool takes a credential as an
argument. Compiling and validating need a b3u.dev account with an
active subscription; the health check and the package tools do not.

## What is kept

The connector keeps a compiled bundle for fifteen minutes so that
Claude can read it, then deletes it. It keeps your sign-in, encrypted,
for at most 24 hours. It does not keep your grammar text and does not
write it to logs. Details: the connector documentation at
https://b3u.dev/docs/CCS_MCP_Connector.pdf and the privacy policy at
https://b3u.dev/privacy.

## Installing without the directory

```
claude mcp add -s user --transport http b3u https://mcp.b3u.dev/mcp
```

## Support and licence

support@b3u.dev. The files in this repository are released under the
MIT licence (see `LICENSE`); the b3u.dev service and the server behind
mcp.b3u.dev are governed by the b3u.dev terms of service at
https://b3u.dev/terms.

*This README and the skill were written with AI assistance from the
author's notes; the service, the code and the claims are the author's.*
