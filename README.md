# client-whatsapp-drafts

Checks every fact first, then drafts a client WhatsApp reply that answers the question asked, ready to paste.

A Claude Code skill. It is part of [cosmisk-skills](https://github.com/vishant-art/cosmisk-skills), a set of skills for running Meta ads for D2C brands. The lessons come from Smashed, our performance marketing agency. Published by [Cosmisk](https://cosmisk.com).

## Install

```bash
git clone https://github.com/vishant-art/client-whatsapp-drafts ~/.claude/skills/client-whatsapp-drafts
```

Start a new Claude Code session and the skill loads. To use it in one project only, clone it into that project's `.claude/skills/` folder.

## Needs

Nothing to install. To check facts before drafting, the skill needs read access to what the reply will rely on: the live website, the ad account and its activity log, and the store's orders and stock.

## First run

In Claude Code, paste the client's message and say:

"Draft a WhatsApp reply to this client message: <message>. Check the live site, ad account and store orders first."

You should get the facts checked with their times, then the reply in a plain code block: the first sentence answers the question with a number, then a next step written as a plan with a time, and a list of anything that could not be checked.

## Inside

- `SKILL.md`: the method and the rules, with the reason for each.

## Use with care

Read the rules in SKILL.md and check what Claude produces before you use it. Example numbers are labelled as examples. Nothing here promises a result.

## Licence

MIT. See [LICENSE](LICENSE).
