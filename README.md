# GutSync plugin

Connect your AI assistant to your GutSync account. You can then tell it what you ate and drank, your symptoms, your bowel movements, your medication or supplement doses, and how you slept, felt and moved, in your own words, and it logs each one to your GutSync diary. It can also record life contexts, the circumstances around those entries (a trip, a diet, your cycle, a stressful stretch, an illness), which GutSync's analysis takes into account. Ask it how your gut has been lately and it reads the insights GutSync computes from your records. Ask what to do today and it reads your daily agenda: what each of your cases needs from you.

You need a GutSync account with an active plan. Which insights are available depends on your plan.

## What's inside

- **The GutSync connector**: the address of GutSync's MCP server, `https://gutsync.com/mcp`. Your assistant connects to it after you sign in to GutSync and approve access.
- **Five skills** that teach the assistant to work the way GutSync's own assistant does:
  - `log`: logging meals, symptoms, bowel movements, doses, sleep, mood, activity and notes, fixing or removing an entry, and recording life contexts;
  - `add-food`: researching and adding a new food, product, restaurant dish or recipe;
  - `add-substance`: adding a medication, supplement or recreational substance;
  - `review`: reading your insights without overstating what the data shows;
  - `cases`: following your cases day by day and passing on GutSync's own instructions for each one.

## Install

### Claude and Claude Code

Where GutSync is listed in your assistant's plugin directory, install it there; otherwise, from Claude Code:

```bash
claude plugin marketplace add gutsyncai/agent-plugin
```

```bash
claude plugin install gutsync@gutsync
```

Then run `/mcp` in Claude Code and sign in to GutSync when asked.

### ChatGPT and Codex

Where GutSync is listed in your assistant's plugin directory, install it there; otherwise, in Codex, add the marketplace:

```bash
codex plugin marketplace add gutsyncai/agent-plugin
```

Then run `codex`, open `/plugins`, choose the GutSync marketplace and install GutSync. Start a new session, and sign in to GutSync when asked.

### Any other MCP client

Add an MCP server (Cursor, VS Code and others), a custom connector (Claude) or an app (ChatGPT developer mode) with this URL:

```
https://gutsync.com/mcp
```

Sign in to GutSync when asked. This gives your assistant the tools without the skills; the server's own instructions cover the essentials.

## Try it

- "Log oatmeal with blueberries for breakfast at 8 in GutSync."
- "Log bloating in GutSync at 10 this morning, then a type 6 at 11."
- "I'm travelling to Lisbon from Nov 12 to 19, add that to GutSync."
- "How has my gut been over the last 30 days in GutSync?"
- "I slept badly last night, maybe a 2 out of 5. Log it in GutSync."
- "What does GutSync need from me today?"

## A daily check-in

GutSync never contacts your assistant on its own. If you want a nudge each day, schedule your own assistant to check in with GutSync, for example every morning at 8. Where your assistant supports scheduled tasks or routines, give it a prompt like:

```
Check my GutSync agenda for today. Tell me in a few lines what each of my cases needs from me, what I still have to log, and anything GutSync flagged. Then ask what I ate for breakfast and log it.
```

The assistant calls `get_agenda`, which returns each case's instruction for the day, written by GutSync from the case's protocol, and what is already logged. It relays those instructions as they are; it never makes up or changes a protocol step. The schedule lives in your assistant, and you can change or stop it there at any time.

## What your assistant can read and write

Everything happens on your own GutSync account, as you. GutSync answers only the requests your assistant makes and never contacts it on its own.

| Can read | Can write |
| --- | --- |
| Your first name and a masked email, so you can confirm which account is connected | New meals, symptoms, bowel movements, substance doses, sleep, moods, activities and notes |
| Which plan you are on | Corrections to your entries |
| Your timezone and the current date and time where you are | Deleting an entry you ask it to delete |
| Your entries, by date or search | New foods and substances, and corrections to the ones you added |
| Your life contexts, by date or search | New life contexts, and ending, correcting or deleting one you ask it to |
| Foods and substances in the catalog | |
| Your computed insights, your daily agenda, and how your cases are going | Opening an observational case you agree to, and changing or closing a case you ask it to |

It cannot change your account, billing or memories, and it cannot read your billing details or memories. It can open an observational case after you say yes to the question GutSync gives it, and change or close a case you ask it to; GutSync notes each of these on the case, naming the app, and includes it in its case updates to you. Challenges and their phases are started in the GutSync app. It cannot delete foods, substances or your account. Entries, foods and substances your assistant creates carry GutSync's general mark for AI-added items, the same one GutSync's own assistant leaves. Life contexts, corrections and deletes are not marked.

A delete cannot be undone, here or in the app. GutSync tells your assistant to delete only what you ask it to remove and to check which entry you mean when it isn't clear, and it refuses a delete whose entry type doesn't match the one the assistant named. The delete returns the entry as it was. An entry deleted by mistake can be logged again from that result through your assistant. A life context deleted by mistake can be recorded again from the result the same way; one that is simply over should be ended, not deleted.

## Where your data goes

- **To GutSync**: what you ask your assistant to log or change, sent to `https://gutsync.com/mcp` over HTTPS and stored in your GutSync account like anything you log in the app.
- **To your assistant**: the entries, catalog items and insights a request needs, returned to the AI app you connected. That app's own terms and privacy policy govern what it does with them.
- **Nowhere else**: the plugin has no other servers, scripts or hooks. When the `add-food` skill needs to look a product up on the web, it tells your assistant to say so first and to search by brand and product name only, never with your symptoms or other health details. You can give it the label instead.

GutSync records and correlates: it does not diagnose or give medical advice, and its patterns are associations, not proof of cause.

## Disconnect

In GutSync, open Settings, then Integrations, then "Your own AI agent". Each app you connected is listed there. Choose **Disconnect** to stop that connection right away; it stays out until you allow it again there. An app you remove and connect again has access again once you approve it, and can show up as a new entry. Disconnecting does not delete the entries the app created, or anything the app itself kept. Also remove GutSync from your assistant to clear it on that side.

## Privacy, terms and support

- Privacy policy: https://gutsync.com/privacy
- Terms of service: https://gutsync.com/terms
- Support: https://gutsync.com/contact

## Security

To report a security vulnerability, contact GutSync at https://gutsync.com/contact.

## License

The plugin (these skills, manifests and this README) is MIT licensed; see [LICENSE](LICENSE). The GutSync service it connects to is covered by GutSync's terms of service.

## About this folder

This folder is published from GutSync's app repository, and changes made here directly are overwritten. Please report problems or suggestions through https://gutsync.com/contact.
