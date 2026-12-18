# Repoark plugin for Claude

This repository holds only the Repoark plugin for Claude. Repoark is a private server for code and AI models that runs on your own network. The software is at [aiprojects2060/Repoark](https://github.com/aiprojects2060/Repoark).

The plugin holds settings and skills. It has no program, no key and no password.

## Add it to Claude

1. In Claude, open **Customize** › **Plugins** › **Add** › **Add marketplace**.
2. Type `aiprojects2060/repoark-plugin` and press **Sync**.
3. Press **Install** next to **Repoark**.
4. Press **Connect** next to Repoark. Claude opens Repoark in your browser.
5. In Repoark, choose what Claude can do and press **Authorise**.

Claude then works with your Repoark. Claude gets each new version of the plugin by itself.

## What Claude can do

- Search code, read files, repositories and merge requests.
- Find AI models in your Repoark and give their scan result.
- Comment, open merge requests, make repositories and commit in Repoark.
- Ask to copy repositories to GitHub. A person always approves that.

An Owner chooses in Repoark which changes wait until a person approves them. Each call goes to the Repoark trust log.

Skills: `commit-to-repoark`, `find-model`, `review-merge-request`, `search-code`.

## Security

- The plugin talks only to Repoark on your own computer: `http://localhost:7070/mcp`. On another computer of your network, Repoark client mode serves the same address at `http://localhost:7071`, through the post-quantum sealed tunnel.
- Connect uses the standard MCP sign-in (OAuth 2.1 with PKCE). Repoark accepts only return addresses on your own computer.
- The access key that Claude gets is a 256-bit random value. It works for 1 hour, and Claude renews it. Repoark keeps only its SHA3-512 hash, in its encrypted database.
- A renewal key works one time. If someone uses a copied one, Repoark disconnects the app.
- Disconnect in Repoark stops the app at once.

## Version

1.2.0

Repoark is proprietary software. This plugin is for Repoark users.
