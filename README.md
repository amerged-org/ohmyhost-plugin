# Build and launch websites and apps directly in Claude

Build websites, forms, client portals and web apps by describing what you need in Claude. Keep improving your project in the same conversation, preview it, and publish it to a shareable URL when you are ready.

ohmyho.st provides hosting and managed PostgreSQL for applications that need a database. Paid workspaces can also add server-side AI chat, images, speech, classifiers and OCR through the hosted gateway, choosing from orq.ai models and an explicit jurisdiction. Create a landing page, collect form submissions or build a customer portal, then return to the same chat to make changes.

![ohmyho.st logo](./assets/icon.png)

## Connect and start

1. Connect ohmyho.st to Claude using your own account.
2. Tell Claude what you want to build and try the app it creates.
3. Ask Claude to put it online when you're happy with it.

You approve access and choose when your app goes live. An ohmyho.st account and hosting credits are required. The connection uses managed OAuth and the declared first-party server at `https://app.ohmyho.st/mcp`; you don't paste tokens into chat.

The plugin has four self-contained workflows: connecting to the correct account/project, preparing supported application source, saving/deploying a concrete version and publishing its inspected preview, and diagnosing failures. They use only the declared remote connector's tools. Vite/React, Next.js, TanStack Start and plain Worker apps follow the hosting contract. For new ordinary chat-built apps, the Vite/React template supplies the initial source. A persisted GitHub binding can deploy an already pushed selected commit; this plugin does not edit or push the GitHub repository.

## Examples

- "Build a booking app for my business. Let me try it, then put it online."
- "Add a customer dashboard to the app we built. Show me how it looks."
- "I like this version. Put it online and give me a link I can share."

## What runs and what data is handled

The package contains four static Markdown Skills, one remote MCP configuration, brand and license files, and shared reference files. It has no hooks, commands, local MCP executable, installer, interpreter, executable helper, extension, local file workflow, environment-variable input or persistent password configuration. It does not execute code on the user's machine, collect local credentials, inspect another application's credential store, or fetch behavioral instructions from outside the package.

Requests to the declared first-party ohmyho.st service can read the selected project's files, saved versions, status, configuration metadata and deployment diagnostics; requested writes save application source, create builds/previews, promote the inspected artifact, or restore/roll back the explicitly selected version. The declared service runs the application's build and hosted code in its own infrastructure. That server-side hosting is the product's function; no local process is launched by this plugin. Cloudflare provides hosting, builds, source control and file infrastructure, the open-source PGCF platform runs managed PostgreSQL on Contabo servers behind the hosting service, and WorkOS handles account identity. The agent does not configure those providers or access their credentials.

When a requested application feature uses AI, its prompts, input files and generated output pass through the ohmyho.st gateway and orq.ai to the selected model provider. The injected gateway credential stays in the application server; it never reaches this chat or the browser. Realtime voice uses the application server. Check the voice flow in the app you build.

Application secrets use protected portal input. One form can group up to ten named secrets for one project and environment. The person enters the values in the form and the chat receives the link and name-only outcomes. Keep private setup and preview links out of application source and shared notes. The workflows send data needed for the selected project action.

On supported Claude hosts, the connector can show your apps, publishing status, a table of data or a next action. These views use the same tool results as the text responses. They do not load external resources or show secret values.

For database exports, migrations from another service, custom domains, mail and billing changes, use the signed-in workspace. The four workflows focus on building, previewing, deploying and troubleshooting your app.

## Documentation and support

The [ohmyho.st platform](https://github.com/amerged-org/ohmyhost) and [PGCF](https://github.com/amerged-org/cloudflare-postgres) are open source. Your app's code stays in your project.

Read the [documentation](https://docs.ohmyho.st/), [support guide](https://docs.ohmyho.st/support), [privacy policy](https://ohmyho.st/privacy), and [terms](https://ohmyho.st/terms). Contact ohmyho.st through [the contact page](https://ohmyho.st/contact).
