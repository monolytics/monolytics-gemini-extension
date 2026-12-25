# Monolytics extension for Gemini CLI

Find where visitors struggle on your website, read visit summaries, open session
replays, and run surveys from Gemini CLI.

[Monolytics](https://monolytics.app) shows how visitors use your website: session
replays, record campaigns, website surveys and an AI assistant that answers
questions about your data. This extension connects Gemini CLI to your own
Monolytics account through the hosted server `https://api.monolytics.app/mcp`.

## Before you start

- A Monolytics account. The Free plan is enough.
- A website with the Monolytics tracking code installed.
- Gemini CLI on a computer with a web browser. The sign-in opens there.

## Install

```bash
gemini extensions install https://github.com/monolytics/monolytics-gemini-extension
```

Restart Gemini CLI, then sign in with your Monolytics account:

```text
/mcp auth monolytics
```

There is no API key.

## Try it

- `Find visits from the last 7 days where people had a problem. Summarize what went wrong and give me the replay links.`
- `Show the results of my active surveys and the main themes in the text answers.`
- `Create a draft survey that asks visitors of the checkout page what is missing. Do not publish it.`

## What it can do

**Read**

- Search visits with filters, and read the details, the recording summary and
  the problems of a visit
- Get a link that opens the session replay in Monolytics
- Read surveys, their statistics and answers, and record campaigns
- Ask Monolytics Assistant a question about your website in plain language
- Check your sites, whether the tracking code sends visits, your plan and its
  limits
- Read the Monolytics help

**Change**

- Create, edit, publish, pause or stop a survey or a record campaign
- Add a site, and manage visitor properties
- Mark test visits, and save chosen visits as a list

**Delete, in two steps**

- Delete a survey, a record campaign or a visitor property. The first step lists
  what would be lost, the second confirms with a one-time code. A deletion is
  permanent.

A new survey or record campaign starts as a draft. A published survey is visible to
your visitors. Monolytics cannot check that Gemini asked you before a change or a
deletion, so keep the tool confirmations of Gemini CLI on.

## Limits

- Gemini gets visit summaries and replay links, not raw recordings.
- Your role in Monolytics decides what Gemini can read and change.
- The extension cannot change your plan, payments or team, delete a site or
  create a public share link.
- You must have the right to record the visitors of your site, with their consent
  where the law requires it.

## Remove access

In Monolytics, open **Settings → Connected Agents** and select **Revoke**. To
remove the extension:

```bash
gemini extensions uninstall monolytics
```

## Help

- Documentation: https://monolytics.app/integrations/gemini-cli/
- Privacy policy: https://monolytics.app/privacy-policy/
- Support and security reports: support@monolytics.app

Released under the [MIT License](LICENSE). The license covers the files in this
repository, not the Monolytics service.
