# Security Policy

## Supported versions

Security fixes go into the latest version on `main`. Older versions don't get backports, so update before reporting.

| Version | Supported |
| ------- | --------- |
| Latest on `main` | :white_check_mark: |
| Anything older | :x: |

If you host your own copy, follow the update steps in your setup guide under [`documentation/`](documentation/).

## Reporting a vulnerability

Please don't open a public issue. [Report it privately on GitHub](https://github.com/hardtokidnap/HUNNY/security/advisories/new) instead.

Include:

- The version (`version` in `package.json`) and how you host the bot
- Steps to reproduce it
- What an attacker could do with it
- PoC if you have it

Leave out bot tokens, database URLs and other people's Discord data. If your own bot token leaked, reset it in the [Discord Developer Portal](https://discord.com/developers/applications) first.

## What happens next

I maintain Hunny on my own, so I can't promise a fixed response time. I'll reply in the private report and post updates there.

- **Accepted:** I'll fix it on `main`, then publish an advisory. I'll credit you unless you'd rather stay anonymous.
- **Declined:** I'll explain why in the report.

For a vulnerability in a dependency such as discord.js, report it to that project. Tell me too if Hunny needs a change because of it.
