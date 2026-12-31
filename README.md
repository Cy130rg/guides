# Guides

**Things you can set up on your own computer: dashboards that your AI builds for you, and tools for working with AI.**

**Where to start:**

- If your computer is slow and you want to know why, start with [the dashboard for your computer](grafana/computer.md).
- If your internet keeps dropping out, start with [the dashboard for your connection](grafana/internet.md).
- If you work with an AI and can't find what it told you last month, start with [xs](https://github.com/Cy130rg/xs).

Pick what you like, you don't need the rest. The dashboards work on Linux and Mac. The tools work on Linux and on Macs with Apple silicon.

## Dashboards in your browser

Your AI does most of the work here. Open a guide, copy the text near the top, and paste it into your AI. The text has a link to the guide, so your AI can read the steps and follow them. Before it changes anything, it tells you what it's going to do and asks if that's all right.

You need an AI that can run commands on your computer, such as [Claude Code](https://claude.com/product/claude-code). The dashboards are made with [Grafana](https://grafana.com/oss/grafana/), a free program that runs on your computer and shows its pages in your browser. If you don't have it yet, setting it up is part of the guide. On Linux, you run a few of the commands yourself, because they need your password.

A small program runs in the background and collects the figures for the dashboard. They stay on your computer. If you don't want a dashboard any more, the same guide tells your AI how to remove it.

- **[Your computer](grafana/computer.md):** how busy the processor, memory, disk, network and graphics have been.
- **[Your internet connection](grafana/internet.md):** when it was down or slow, and usually whether the problem was in your own network or beyond it. To test the connection, it contacts a few servers on the internet, and the guide says which ones.

## Tools for working with AI

You install each of these yourself, with one or two commands.

- **[xs](https://github.com/Cy130rg/xs)** saves your AI coding sessions and lets you search them. You can look up why you did something months ago.
- **[sudoify](https://github.com/Cy130rg/sudoify)** helps when your AI needs a command run with your password. It puts the commands in a list and gives you the reason for each one, and you choose which ones to run.

## Questions

If something doesn't work, or you'd like a guide that isn't here, [ask on GitHub](https://github.com/orgs/Cy130rg/discussions). If you find a security problem in a guide, please [report it privately](https://github.com/Cy130rg/guides/security/advisories/new), not in a discussion. You can see everything we make on [cy130rg.com](https://cy130rg.com).

[Apache 2.0](LICENSE). Copyright 2026 Carson Day.
