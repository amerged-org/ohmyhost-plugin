# Start a new app in chat

Use the managed `vite-react` template and TypeScript. Render the actual page at
`/`. For data or sign-in, use edge mode with the API companion at
`src/ohmyhost/companion.ts` for same-origin `/api/*` routes. Connect the form and
sign-in controls to these routes. Preserve the customer's choice of sign-in provider.
For a lightweight HTTP handler, server-rendered HTML or a scheduled job, use a
plain TypeScript Worker with `runtime.mode: functions`. Export `fetch` from
`src/ohmyhost/worker.ts` and put `scheduled` on the same default export for a cron.
Keep the starter's manifest and lockfile and enable only the capabilities in use.

For Next.js App Router, use an existing project with its matching lockfile.
There is no managed Next.js starter. If the customer needs a new Next.js
project, they can connect a prepared repository. For a new app without a
framework preference, use the managed Vite starter.

Use the [source pointers](source-pointers.md) for framework and application contracts.
Keep the managed starter's runtime dependency and locked versions. Prefer
existing dependencies. For supported additions, the hosted build can resolve new
dependencies while preserving the original pins. Verify the resulting preview.
If the build needs a different dependency graph, ask the maintainer for a
matching manifest and lockfile before proceeding.

Save the real app and [open its private preview](../../ohmyhost-deploy/references/preview.md)
before deploying.

## Staff access and managed requests

For staff invitations and password resets, build email links from the server-configured
canonical HTTPS origin of the selected application environment. On projects
configured for Native Auth, the project Owner can invite a directory user and
the app assigns the tenant role. For app-owned auth, use its owner-authorized
bootstrap or a signed-in administrator with permission for that tenant. Verify
the delivered link, its single use, subsequent sign-in and any required MFA.

On customer runtime 0.1.82, managed mail and storage requests must handle
redirects manually. Runtime 0.1.85 provides this behavior for SDK requests by
default. Keep the same redirect policy for signed file access and use only
the returned address and required headers.
