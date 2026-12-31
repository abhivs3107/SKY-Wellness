<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.

## What Lovable manages

Rules outside this block are the project's own. Change the pieces below in
Lovable, not by hand. With the [Lovable MCP](https://mcp.lovable.dev)
connected, `send_message` asks Lovable to do it; otherwise ask the user to
use the editor.

- **Database.** Do not add or edit `supabase/migrations/` or `drizzle/`.
  Ask Lovable to change the schema.
- **Generated files.** Do not edit a file whose header says it is automatically
  generated.
- **AI gateway.** Keep model calls on Lovable's gateway, and keep
  `LOVABLE_API_KEY` out of browser code.
- **Connectors.** Lovable provides native connectors. `list_connectors` shows
  which are enabled; `get_connector_setup_url` only returns the dashboard link. When a
  connector is enabled, calls go through the connector gateway and need
  `LOVABLE_API_KEY`. When Lovable does not provide one, users can bring their
  own key and store it in Secrets.
- **Secrets.** Lovable manages them. Do not put secret values in the repo.
<!-- LOVABLE:END -->

## Project decisions
- The phone app (`expo/`) is the product; the web app is its backend, a public information website (`/`, `/gym`, `/physiotherapy`, `/supplements`, `/contact`, `/privacy`) and the owner portal at `/skywellnessmanager`. Why: the user asked for an iPhone and Android app, then a public website; requests on the website go through WhatsApp or phone, not forms.
- Public website pages read data through `getSiteCatalog` (publishable-key client under the anon RLS policies) and wrap content in `SiteShell`; the owner portal does not use `SiteShell`. Why: one public read path, and the portal stays separate from the public site.
- Integrate each router's QueryClient with SSR hydration; keep the provider in the root. Why: browser hydration reuses server-loaded catalogues instead of fetching them again.
- Phone data goes only through operations in `src/routes/api/public/` and `expo/lib/api.gen.ts`; the owner portal uses the browser Supabase client under RLS with `has_role(..., 'admin')`. Why: installed builds depend on the API contract; RLS is the portal's guard.
- IDs in API schemas are `z.guid()`, not `z.uuid()`. Why: seeded category IDs are not version-4 UUIDs.
- Admin access is granted by email through `admin_invites` and `set_admin()`; never by editing roles directly. Why: owners change admins themselves.
- The phone app is dark only (`useAppColorScheme` returns "dark"). Why: one look taken from the gym's walls.
