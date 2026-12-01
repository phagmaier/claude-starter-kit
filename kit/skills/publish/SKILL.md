---
name: publish
description: Put the user's website or app on the internet with Vercel, or publish the latest changes, and give them the public link. Use when the user wants to publish, launch, go live, share their site, or connect a domain name.
disable-model-invocation: true
---

# Publish

Publishing makes the project public, so confirm with the user before the first publish. Hosting uses Vercel, connected to the project's GitHub repository: after the first setup, every push to GitHub publishes automatically.

## Before publishing

- Check that everything is committed, that the app builds, and that it works in the preview. Fix problems first.
- Make sure no secrets are in the repository. Secret keys belong in Vercel's environment variables, not in the code.
- If the project has no GitHub repository, create one: `gh repo create <name> --private --source . --push`. If the GitHub CLI isn't signed in, tell them this needs a one-time setup and suggest they ask their son, or run the setup kit again.

## First publish

Check whether a Vercel connector is available. If it is, use it for what it supports, such as checking deployments and reading build errors.

The one-time connection happens on vercel.com. Walk them through it click by click, saying what they should see after each step:

1. Go to vercel.com and sign up or log in with "Continue with GitHub". Choose the free Hobby plan.
2. Click "Add New…" and then "Project". Find the project's repository in the list and click "Import". If it's missing, click the link to adjust GitHub app permissions and give Vercel access to the repository.
3. If the project needs secret keys, show them exactly which names and values to add under "Environment Variables". Read the values from `.env` and give them one at a time.
4. Click "Deploy" and wait for the confetti.

Get the public link (something like `name.vercel.app`) from them or from the connector. Open it and check it works like the preview. Record the link and the hosting setup in `AGENTS.md`.

## Later publishes

Push to GitHub. Vercel publishes automatically within a minute or two. Check that the live site shows the change, and give them the link.

If a publish fails, read the build error through the connector, or ask them to copy the error from the Vercel dashboard. Fix it and push again.

## Custom domain

If they want their own address, like `mybusiness.com`, explain that a domain costs roughly $10–20 a year. They can buy one through Vercel (project → Settings → Domains) or connect one they already own. Walk them through it on the screen they're using.
