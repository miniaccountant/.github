# .github

The organization profile and the issue config other repositories inherit.
Public.

```
profile/README.md          what renders at github.com/miniaccountant
profile/assets/            the logo the profile page loads
ISSUE_TEMPLATE/config.yml  shared issue config — no forms, contact links only
```

## Rules for editing the profile

**No links to private repositories.** This page is public; `mobile`, `webapp`,
`functions`, `firebase`, `admin`, `api`, `ad` and `design` are not. A link to
one renders as a 404 for every visitor outside the organization, and the profile
is the first page anyone sees. **Only `mcp-setup` and `bigquery-views` are
public** — link those two and nothing else in the organization.

Anything the profile needs from the product links to the site rather than to the
repository behind it. `ad.miniaccountant.app` is served out of the private `ad`
repository, but the served page is public whatever the repository is, and it is
the canonical location anyway. Same for `miniaccountant.app` and
`api.miniaccountant.app`.

**Never link `/discussions`.** Discussions is disabled on every public
repository in this organization, so the tab 404s. If it is ever enabled, verify
it before linking. This is why the issue config routes to support by mail
instead of to a Discussions board.

**Check that a link resolves before adding it.** Anonymously, not signed in:

```bash
curl -s -o /dev/null -w '%{http_code}\n' <url>
```

Two caveats when checking from an agent session. A `403` from `github.com` is
usually the session's own repository-scoping proxy rather than GitHub — the body
says so, so read it before believing the status. And the product sites are SPAs
that answer `200` with an HTML shell for paths that do not exist, so a `200`
from `miniaccountant.app/<anything>` proves nothing on its own; open the path or
check the asset's content type.

## Why the logo is here

`raw.githubusercontent.com` serves public repositories only, so a profile
pointing at the private `design` repository loads nothing. The icon in
`profile/assets/` is a copy kept here for that reason, taken from
`ad.miniaccountant.app/assets/img/logo.png`.

The site stays the source of truth. When the icon changes there, refresh this
copy — it will not update itself. There is only one variant, and it is a
transparent PNG that reads on both light and dark backgrounds, so the profile
uses a plain `<img>` rather than a `<picture>` with a dark-mode source. If a
dedicated dark lockup ever exists, that is the point to switch.

## Tone

The profile sells the product to a small-business owner, not the architecture to
an engineer — most visitors arrive from an app store or a search, not from a
repository. Each feature is stated as what it spares the reader rather than what
it implements: tax is computed rather than typed, currency conversion has three
answers because businesses care which one, invoices are files because records
should outlive a subscription. Keep that pairing if you edit it — the feature
without the reason is a spec sheet.

The surfaces section exists because the same workspace being reachable from the
app, an assistant, MCP and Telegram is the actual claim. Keep the point that
they share one account and one dataset; that is what makes it a workspace rather
than four products.
