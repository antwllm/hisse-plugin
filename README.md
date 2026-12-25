# Hisse

Put the website or app you built with your AI assistant online, without leaving the conversation.

You say "put my website online". Your assistant looks at the project, prepares it, sends it to Hisse, fixes what fails and
gives you the address. Later, "put the new version online" is enough. If you already own a domain name, it guides you
through connecting it.

Hisse is a French web hosting service. The tools, the account pages and the support are in French; your assistant answers
in your language.

## What you need

- A Hisse account: <https://www.hisse.fr>. This plugin is free and open source. Hosting is a separate paid service.
- An assistant that can run a command in your project folder (Claude Code, Codex, Cursor, Antigravity, VS Code...). A chat
  without access to your files can list your sites and read their logs, but it cannot upload a project.

The first time, your assistant opens a page on hisse.fr where you sign in and click "Autoriser". You never paste a key or a
password in the conversation. You can remove the access at any time from your Hisse account.

## Install

Claude Code:

```
/plugin marketplace add antwllm/hisse-plugin
/plugin install hisse@hisse
```

Codex:

```sh
codex plugin marketplace add antwllm/hisse-plugin
codex plugin add hisse@hisse
```

Antigravity:

```sh
agy plugin install https://github.com/antwllm/hisse-plugin
```

Any other assistant that supports remote MCP servers: add `https://mcp.hisse.fr/mcp`.

## Try it

- "Put my website online with Hisse."
- "My Hisse site shows an error. Read its logs and fix it."
- "Connect my domain name to my Hisse site."

## What the plugin does, runs and sends

It contains one skill (`skills/deployer/SKILL.md`, plain text instructions) and the address of one MCP server. No hook, no
script, no package to install.

- **In your project**, the assistant may write a `Dockerfile` and a `.dockerignore`, adjust the listening port or the start
  script, and note the site name in your project's instructions file. It tells you what it changed.
- **It uploads the project folder** with one `tar | curl` command, written in full in the skill, to a single-use address on
  `https://api.hisse.fr`. The `node_modules`, `.git` and `.next` folders and every `.env*` file stay on your computer.
- **Environment variables** your site needs are sent to Hisse through the `definir_variables` tool, stored encrypted, and
  never returned by any tool.
- **It connects to** `mcp.hisse.fr` (tools), `www.hisse.fr` (sign-in) and `api.hisse.fr` (upload). Nothing else.
- **The published site is public.** Deleting a site or detaching a domain requires your confirmation.

| Tool | What it does |
| --- | --- |
| `lister_sites` | Lists your sites, their address and state |
| `creer_site` | Reserves a site name and its address |
| `preparer_envoi` | Opens a deployment and returns a single-use upload address |
| `statut_deploiement` | Follows a deployment, returns the build log when it fails |
| `journaux` | Reads the last lines written by a site |
| `definir_variables` | Sets the site's environment variables |
| `supprimer_site` | Deletes a site, after confirmation |
| `ajouter_domaine`, `verifier_domaine`, `retirer_domaine` | Connect, check or detach a domain you own |

## If something goes wrong

- The Hisse tools are missing or the access has expired: reconnect Hisse in your assistant's MCP settings (`/mcp` in Claude
  Code, `codex mcp login hisse` in Codex).
- The build fails: ask your assistant to read the log and try again. A failed update leaves the previous version online.

Help (in French): <https://www.hisse.fr/aide> · Contact and security reports: contact@hisse.fr

Privacy: <https://www.hisse.fr/confidentialite> · Terms: <https://www.hisse.fr/cgu>

## En français

Hisse met en ligne le site ou l'application que vous avez créé avec votre assistant. Dites « mets mon site en ligne » : il
prépare le projet, l'envoie, corrige ce qui bloque et vous donne l'adresse. Il vous faut un compte sur
[www.hisse.fr](https://www.hisse.fr). Le plugin est gratuit et son code est ouvert ; l'hébergement est un service payant à
part. Le branchement, assistant par assistant : [www.hisse.fr/assistants](https://www.hisse.fr/assistants).
