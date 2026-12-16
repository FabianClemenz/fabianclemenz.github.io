+++
title = "Home Assistant and MCP: Never Without OAuth"
authors = ["Fabian Clemenz"]
description = "How to connect Claude Code to Home Assistant with ha-mcp, and why an MCP endpoint without OAuth is one leaked URL away from giving strangers your home"
tags = ["home assistant", "mcp", "oauth2", "claude code", "security", "smart home", "nabu casa"]
categories = ["smart home", "security"]
slug = "home-assistant-mcp-oauth"
date = 2026-12-13T16:30:00+01:00
draft = false
+++
#### *or: A secret URL is not a lock*

If you only take one thing from this article: **never expose an MCP server without OAuth.** Without it, the address is all somebody needs, and addresses leak.

I use Claude Code to work on my Home Assistant: dashboards, automations, the heating schedule. The connection between the two is the Model Context Protocol (MCP), a standard way to give AI clients access to tools. It works very well. That's exactly why you should think about who else could use it.

## The setup

I use [ha-mcp](https://github.com/homeassistant-ai/ha-mcp), a community project. Home Assistant also has its own [MCP server](https://www.home-assistant.io/integrations/mcp_server/), but ha-mcp goes much further when it comes to configuring things: it can edit automations, scripts and dashboards.

It consists of two apps (formerly called add-ons):

* the **MCP server**, which provides the tools
* the **Webhook Proxy**, which makes it reachable through the address your Home Assistant already has

The proxy works with Home Assistant Cloud (Nabu Casa) or your own reverse proxy. You end up with an address like this:

```text
https://<your-home-assistant>/api/webhook/mcp_<long random id>
```

## The problem: OAuth is off by default

As of writing (proxy version **3.0.6**), the option `enable_oauth` is `false` by default. The documentation is open about what this means: the URL is then the only credential, and you should treat it like a password.

The ID is long and random. Nobody will guess it. But nobody has to guess it, because a URL isn't treated like a password by anything that touches it:

* it's stored in plain text in the config file of your client
* it appears in the logs of proxies and servers
* it ends up in screenshots, backups and support requests
* it gets copied into chats

This isn't theoretical. I asked Claude Code to change something in my MCP configuration, and it printed the complete URL into the conversation. Nobody attacked me, nobody made a big mistake. It just happened.

Without OAuth, I would have had to assume that everybody with access to that conversation can control my home. With OAuth, it was an address. Knowing where I live doesn't open my front door.

And this door leads to a lot: lights and heating, but also locks, alarm systems, and the information whether anybody is at home. A server that can edit automations can also leave something behind that keeps running after you've closed the hole.

## Turning on OAuth

Set these two options in the configuration of the Webhook Proxy:

```yaml
enable_oauth: true
oauth_mode: ha_auth
```

* `ha_auth` is the recommended mode. Home Assistant itself is the authorization server, so you sign in with your normal account. You don't need a client ID or a secret.
* `legacy` is an older mode with its own client ID and secret. It's deprecated, so don't use it for new setups.

Set `oauth_mode` explicitly. If you leave it empty, the app decides, and after an upgrade it can stay on `legacy`.

If you don't use Nabu Casa, also enter your public address as `remote_url`.

## Connecting Claude Code

You'll find the URL in the log of the proxy app. Then:

```bash
claude mcp add --transport http -s local home-assistant <url>
```

`-s local` limits the server to the current project folder. My smart home has no business in any other project.

In Claude Code, run `/mcp`, select the server and authenticate. The browser opens, you sign in to Home Assistant and approve the access. Claude Code stores the token and sends it with every request.

What happens in the background is standard OAuth: the server answers the first request with `401` and tells the client where to find its authorization details. The client follows them and sends you to the login.

## Check it yourself

Don't trust a checkbox. Send a request **without** a token:

```bash
curl -i -X POST "<url>" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"test","version":"1"}}}'
```

This is the answer you want to see (shortened):

```text
401 Unauthorized
WWW-Authenticate: Bearer realm="MCP Proxy", resource_metadata=...
```

If you get a `200` and a friendly list of capabilities instead, your home is open to everybody who knows the address. Switch the proxy off until OAuth works.

This test is useful for every MCP server, not only for this one.

## When the login works, but the token is rejected

I moved my connection from my own domain to the Nabu Casa address. After that, the login succeeded, but Claude Code reported:

```text
Got new credentials, but home-assistant rejected them on reconnect.
```

The documentation recommends removing the connector and adding it again whenever the address or the OAuth mode changes. So decide on one address, enter it everywhere, and start with that when you run into this message:

```bash
claude mcp remove home-assistant -s local
claude mcp add --transport http -s local home-assistant <url>
```

## What OAuth doesn't solve

OAuth answers the question *who* gets in. It doesn't limit what happens afterwards.

**Every account has full access.** In `ha_auth` mode, any account that can sign in gets admin-equivalent access through MCP, no matter which permissions it has in Home Assistant. This includes the account for the kids and the one on the tablet in the hallway. So use strong passwords, turn on multi-factor authentication, and delete accounts nobody needs.

**The AI makes mistakes, too.** ha-mcp has a `read_only_mode`, which removes all writing tools. That's a good way to start. You can also disable single tools. And make a backup before you let it change things.

**Read before you approve.** Claude Code asks before it uses a tool. For a tool that opens the garage, "always allow" is the wrong answer.

**Know how to get rid of access.** If you lose a device, remove the session of the connector in your Home Assistant profile.

## And if the URL has leaked?

* **With OAuth:** check with the request above that you get a `401`. Then you can relax. Changing the ID is optional.
* **Without OAuth:** turn off the proxy immediately and enable OAuth before you turn it on again. Then look at your automations, scripts and users for anything you didn't create.

There is no option for changing the ID. The proxy creates it once and keeps it, also after a restart. One more reason not to rely on it as a password.

## Conclusion

A hard to guess address is fine as an additional layer, but it must never be the only one. Turn on OAuth, send one request without a token, and only be satisfied when you see the `401`. It takes a few minutes, and it's the difference between a leaked address and a leaked home.
