# Tegata (手形)

> *Tegata* — handprint, a personal mark. User, group and invite management for
> [Authelia](https://www.authelia.com/)'s file user backend.
>
> **[phyberapex.github.io/tegata](https://phyberapex.github.io/tegata/)**

Authelia's file backend is a YAML file you edit by hand, with argon2 hashes you generate on
the command line. Tegata is the admin UI for it: it writes `users_database.yml` for you,
keeps groups, invites, password-reset tokens and group bundles in its own SQLite file, hands
out self-registration links, and stays honest about a file it does not fully own — it hashes
the users file to notice edits made behind its back, parses Authelia's main configuration to
preview what each group is actually granted, and refuses the one write that would lock every
admin out of SSO.

![Users list with per-user groups, reset links and enable/disable actions](docs/screenshots/users.png)

## Quickstart

From zero to an admin login, assuming Authelia is already running with the file user backend:

1. **Create the `tegata` group in Authelia and add your own user to it.** In
   `users_database.yml`, add `tegata` to your user's `groups:`. Members of this group
   (`OIDC_REQUIRED_GROUP`) get the admin UI; everyone else who logs in with Authelia gets the
   self-service profile page. Skip this step and every OIDC login lands on the profile page
   with no explanation.
2. **Add the OIDC client to Authelia.** Copy the client block from
   [Authelia configuration](#authelia-configuration) into your `configuration.yml`, and make
   sure `authentication_backend.file.watch: true` is set so Tegata's writes take effect
   without a restart.
3. **Generate the admin password hash and the JWT secret** with the commands in
   [Running it](#running-it): the `authelia crypto hash generate argon2` command for
   `TEGATA_ADMIN_PASSWORD_HASH`, and `openssl rand -hex 32` for `TEGATA_JWT_SECRET`.
4. **Copy [`.env.example`](.env.example) to `.env`** and fill in the required variables
   (`TEGATA_ADMIN_PASSWORD_HASH`, `TEGATA_JWT_SECRET`) and the `for SSO` ones (`OIDC_ISSUER`,
   `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`, `OIDC_REDIRECT_URI`). Keep the hash inside the single
   quotes, or Compose mangles its `$` signs. Everything else is optional;
   see [Environment variables](#environment-variables) for `PORT`, `TRUST_PROXY`, `SITE_NAME`,
   `NATIVE_LOGIN_CIDRS` and the rest.
5. **Add the compose service** from [Running it](#running-it) (or start from
   [`docker-compose.yml`](docker-compose.yml)), start it, open your Tegata URL and click
   **Login with Authelia**.

**Something went wrong?**

- *No password form on the login page* — that is the [break-glass fence](#trust-model--read-this-first)
  at work: your source address is outside `NATIVE_LOGIN_CIDRS`. Behind a reverse proxy, check
  that `TRUST_PROXY` matches the number of hops, so Tegata sees the client's address and not
  a proxy's.
- *Logged in, but landed on the profile page instead of the admin UI* — your user is not in
  the `tegata` group (or whatever `OIDC_REQUIRED_GROUP` names). Add it (step 1) and log in
  again.
- *`invalid_client` from Authelia* — the client's `token_endpoint_auth_method` does not match
  what Tegata sends; use `client_secret_post` as in the
  [client block](#authelia-configuration), and put the secret's hash in Authelia and its
  plaintext in `OIDC_CLIENT_SECRET`.

## Trust model — read this first

- **Tegata does its own authentication.** Do not put it behind Authelia's forward-auth: it has
  to keep working when Authelia is down, because repairing Authelia's users file is what it is
  for. Run it behind your reverse proxy with TLS, and nothing else in front.
- **OIDC is the everyday door.** Anyone can log in with Authelia; members of
  `OIDC_REQUIRED_GROUP` get the admin UI, everyone else gets a self-service profile page
  (display name, email, password) and nothing more.
- **The password login is a break-glass path, not a second door.** One shared password, no
  second factor, a 24-hour admin session — so it is only answered from the source networks
  `NATIVE_LOGIN_CIDRS` names (IPv4 or IPv6 CIDRs; default: the three private IPv4 ranges plus loopback) and
  refused everywhere else before the password is even looked at. The login page asks the
  backend which doors to show, so a caller outside the fence never sees the form. A VPN
  client that gets a private address is inside the fence on purpose. The fence is a
  reachability precondition, not an authentication factor; the password is still what
  authenticates, so pick a long one.
- **The container runs as root by default**, because Authelia's default is a root-owned
  `0600` `users_database.yml` and Tegata is its writer. The example compose file drops every
  capability, forbids privilege escalation and mounts the root filesystem read-only instead.
  Nothing in Tegata needs uid 0: if your Authelia runs as another uid, run Tegata as the same
  uid with `user: "1000:1000"` and make sure the users file and `/data` are writable by it.
- **Tegata never writes Authelia's main configuration.** It reads `configuration.yml` for
  the Access Preview and nothing else.

![Login page: the Authelia door on top, the break-glass admin password below it](docs/screenshots/login.png)

## 🤖 AI Disclaimer

> **Heads up!** Tegata is developed with heavy use of AI coding tools. Issues and pull
> requests may be triaged, commented on, or authored by an AI agent, with a human maintainer
> reviewing before anything is merged. AI-assisted contributions are welcome too; see the
> [AI policy](CONTRIBUTING.md#ai-policy) for the ground rules.

## Features

- **Users** — create, edit, delete, disable and re-enable, reset passwords (argon2id). Every
  change round-trips through `users_database.yml` with an atomic swap, so Authelia's file
  watcher never sees a half-written file.
- **Groups** — created in the UI or seeded at startup from whatever groups existing users
  already carry, so the Groups page can never be missing one in use. Deleting a group strips
  it from every user, invite and bundle that still names it, after a confirmation.
- **Group bundles** — named sets of groups ("Family member") that expand into a plain group
  list when you create an invite or a user. No live link afterwards.
- **Invites** — expiring, single-use self-registration links (7 days by default), optionally
  pre-filled and optionally emailed. The recipient picks their own username and password.

  ![Create Invite modal with groups, expiry and optional pre-filled details](docs/screenshots/create-invite.png)

- **Reset tokens** — a 1-day link that lets one existing user set a new password, for when
  they have forgotten it. One outstanding token per user.
- **Email delivery** — invite and reset links go out over SMTP when configured, best-effort
  and never blocking the create; the copy-link and QR-code paths are always there.
- **Out-of-band edit detection** — the users file is hashed after every write; an edit by
  anything else shows a banner until an admin accepts the new baseline. It never blocks.

  ![Banner: the users database was modified outside Tegata, with an Accept current state button](docs/screenshots/integrity-banner.png)

- **Access Preview** — a read-only, per-group summary of what Authelia's `configuration.yml`
  grants (the `{group}` domain placeholder, `group:` subject rules, subjectless rules granted
  to everyone, OIDC authorization policies), plus config-level notes such as an authorization
  policy no client references or an `access_control.default_policy` that isn't `deny`.

  ![Access preview for one group: the domains and OIDC apps Authelia grants it](docs/screenshots/access-preview.png)

- **Enabled-Count Guard** — a delete, disable or group change that would leave fewer than two
  enabled users, or empty a guarded group of its last enabled member, is refused until
  confirmed.
- **Observability** — Prometheus metrics on `/metrics` (HTTP latency and size histograms,
  plus `tegata_native_login_total`, which should stay flat), a runtime log-level endpoint,
  and `/api/health`.

## Compatibility

Tegata is tested against **Authelia 4.39** (the file authentication backend, `users_database.yml`).
It assumes the per-user keys `displayname`, `password`, `email`, `groups` and `disabled`. Older
4.3x versions are untested rather than known to be broken.

- **Unknown per-user keys are preserved, not shown.** Authelia 4.39 added further per-user
  attributes (`given_name`, `family_name`, the `extra:` map and friends). Tegata keeps them
  verbatim on every write, but the UI neither shows nor lets you edit them. Edit those in the
  file directly.
- **Access Preview scope.** It understands `access_control.rules`, `{group}` placeholders and
  OIDC `authorization_policies` only. Anything else in `configuration.yml` is not reflected.
- **Password hashes.** Tegata writes argon2id. Authelia also accepts other digests it finds in
  the file, and Tegata never rewrites a hash it did not create — only a password set or reset
  through Tegata produces a new argon2id hash. Tegata can only check a current password against
  an argon2 hash, so a user with any other digest cannot change their password on the profile
  page; an admin has to send them a reset link (or reset it) instead.

## Running it

The image is `ghcr.io/phyberapex/tegata`, built for `linux/amd64` and `linux/arm64`. Pin a
version tag; `:next` tracks `main`.

```yaml
services:
  tegata:
    image: ghcr.io/phyberapex/tegata:2.1.6 # x-release-please-version
    env_file: .env
    environment:
      - NODE_ENV=production
      - TRUST_PROXY=1
      - TEGATA_DB_PATH=/data/tegata.db
      - AUTHELIA_USERS_FILE=/authelia-config/users_database.yml
      - AUTHELIA_CONFIG_FILE=/authelia-config/configuration.yml
    volumes:
      - tegata-data:/data
      - ./authelia/config:/authelia-config
    read_only: true
    tmpfs: [/tmp]
    cap_drop: [ALL]
    security_opt: [no-new-privileges:true]
    restart: unless-stopped
```

Any TLS-terminating reverse proxy works; Tegata listens on port 3000 and needs nothing proxy-specific.
[`docker-compose.yml`](docker-compose.yml) is the full, proxy-agnostic example.
[`examples/docker-compose.traefik.yml`](examples/docker-compose.traefik.yml) adds Traefik labels as an
override (`docker compose -f docker-compose.yml -f examples/docker-compose.traefik.yml up -d`), and
[`examples/Caddyfile`](examples/Caddyfile) shows Caddy proxying to `tegata:3000`. Set `TRUST_PROXY`
to the number of proxies in front (see below). [`.env.example`](.env.example) lists every variable with a comment. The two volumes are the
whole integration: Tegata needs read-write access to the directory Authelia mounts its
configuration from, and a place for its own SQLite file.

Generate the admin password hash with Authelia itself:

```sh
docker run --rm authelia/authelia:latest authelia crypto hash generate argon2 --password 'yourpassword'
```

Compose interpolates `$` in an `env_file` as well as in `environment:`, so an unquoted hash
arrives mangled and refuses to boot. In an `env_file` such as `.env`, wrap the hash in single
quotes (`TEGATA_ADMIN_PASSWORD_HASH='$argon2id$v=19$…'`) or double every `$`; in a compose
`environment:` list every `$` has to be doubled (`$$argon2id$$…`).

### Authelia configuration

Tegata is an OIDC client of Authelia. The policy admits every authenticated user — Tegata
decides admin versus self-service by group membership itself:

```yaml
identity_providers:
  oidc:
    authorization_policies:
      tegata:
        # or two_factor
        default_policy: one_factor
    clients:
      - client_id: tegata
        client_name: Tegata
        # authelia crypto hash generate pbkdf2 --variant sha512
        client_secret: $pbkdf2-sha512$...
        public: false
        authorization_policy: tegata
        require_pkce: true
        pkce_challenge_method: S256
        redirect_uris:
          - https://tegata.example.com/api/auth/oidc/callback
        scopes: [openid, email, profile, groups]
        userinfo_signed_response_alg: none
        token_endpoint_auth_method: client_secret_post
```

Authelia must be watching the users file (`authentication_backend.file.watch: true`) so
Tegata's writes take effect without a restart. Put `tegata` in
`ACCESS_PREVIEW_OPEN_POLICIES` so the Access Preview does not keep noting that the policy is
open — it is open on purpose.

### Environment variables

| Variable | Required | Default | What it does |
|---|---|---|---|
| `TEGATA_ADMIN_PASSWORD_HASH` | yes | — | argon2id hash of the break-glass password; a value that does not start with `$argon2id$`, `$argon2i$` or `$argon2d$`, or that argon2 cannot parse, refuses to boot (in an `env_file` wrap it in single quotes; in a compose `environment:` list every `$` has to be doubled) |
| `TEGATA_JWT_SECRET` | yes | — | signs the session cookie; `openssl rand -hex 32`; at least 32 characters, and the `change-me` placeholder or anything shorter refuses to boot |
| `OIDC_ISSUER` | for SSO | — | Authelia's URL, e.g. `https://auth.example.com` |
| `OIDC_CLIENT_ID` | for SSO | — | the client id from Authelia's config |
| `OIDC_CLIENT_SECRET` | for SSO | — | the client secret's plaintext |
| `OIDC_REDIRECT_URI` | for SSO | — | `https://<tegata host>/api/auth/oidc/callback`; also what the callback validates against and sends as `redirect_uri` in the token exchange, so it must match Authelia's registered redirect URI exactly (the request's `Host` is not used) |
| `OIDC_REQUIRED_GROUP` | no | `tegata` | the Authelia group that gets an admin session; always a guarded group. **Create it in Authelia and add yourself, or every OIDC login lands on the self-service page** |
| `AUTHELIA_USERS_FILE` | no | `/authelia-config/users_database.yml` | the file Tegata writes |
| `AUTHELIA_CONFIG_FILE` | no | `/authelia-config/configuration.yml` | the file the Access Preview reads |
| `TEGATA_DB_PATH` | no | `/data/tegata.db` | SQLite file for groups, invites, tokens, bundles, the baseline hash |
| `GUARDED_GROUPS` | no | — | comma-separated groups the Enabled-Count Guard also refuses to empty, e.g. `admins` |
| `ACCESS_PREVIEW_OPEN_POLICIES` | no | — | comma-separated OIDC authorization policies left open on purpose |
| `PORT` | no | `3000` | TCP port the backend listens on; a non-numeric or out-of-range value refuses to boot |
| `HOST` | no | `0.0.0.0` | address the backend binds to. The image's healthcheck probes `127.0.0.1`, which matches the default; if you set `HOST` to an IPv6-only address (e.g. `::1`) the healthcheck will fail and the container turns `unhealthy`, so override the healthcheck too |
| `NATIVE_LOGIN_CIDRS` | no | `10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,127.0.0.0/8` | IPv4 or IPv6 CIDRs (e.g. `fd00::/8`) the password login answers from; `::1` is always admitted; a malformed entry refuses to boot |
| `PUBLIC_URL` | when `SMTP_HOST` is set, otherwise derived/unused | derived from the origin of `OIDC_REDIRECT_URI` | what the links in outgoing emails start with; must be an absolute `http(s)` URL. Boot fails if `SMTP_HOST` is set and neither this nor `OIDC_REDIRECT_URI` is |
| `SMTP_HOST` | for email | — | unset disables email delivery entirely |
| `SMTP_PORT` | no | `587` | integer 1-65535; anything else refuses to boot |
| `SMTP_SECURE` | no | `true` on port `465`, otherwise `false` | `true` uses implicit TLS (TLS from the first byte); `false` connects in plaintext and upgrades with STARTTLS |
| `SMTP_REQUIRE_TLS` | no | `true` when `SMTP_USERNAME` is set, otherwise `false` | when `SMTP_SECURE` is `false`, refuse to send unless STARTTLS succeeds. Set `false` only for a trusted local relay without TLS |
| `SMTP_USERNAME` / `SMTP_PASSWORD` | no | — | both or neither |
| `SMTP_SENDER` | no | `Tegata <noreply@example.com>` | the From header |
| `SITE_NAME` | no | `Tegata` | the name shown in invite and reset emails, the login, register and reset pages, and the browser tab |
| `TRUST_PROXY` | no | `1` | the hops between the client and Tegata: a count (`2`), IPs/CIDRs (`10.0.0.0/8,172.16.0.0/12`) or `loopback`/`linklocal`/`uniquelocal`; an empty or unparseable value refuses to boot |
| `USERNAME_PATTERN` | no | `^[a-z0-9][a-z0-9._-]{0,63}$` | the regular expression new usernames (created by an admin or chosen on invite redemption) must match; existing users are never re-checked; a pattern that does not compile refuses to boot. Email addresses are unique too: creating a user, redeeming an invite or changing an email (admin edit or `PATCH /api/profile`) to an address already on another user (compared trimmed and case-insensitively) answers `409 That email address is already in use`, as Authelia's file backend requires once `search.email` is on; duplicates already on file are left alone and only a new or changed address is checked |
| `ARGON2_MEMORY_KIB` / `ARGON2_ITERATIONS` / `ARGON2_PARALLELISM` | no | `65536` / `3` / `4` | the argon2id cost of password hashes Tegata generates (see [Tuning password hashing](#tuning-password-hashing)); positive integers, memory at least 8 × parallelism; anything else refuses to boot |
| `STATUS_ENDPOINT_TOKEN` | no | — | enables `GET /api/status` and is the token it requires (`Authorization: Bearer <token>`, or `?token=`); unset, the endpoint is a 404 |
| `NODE_ENV` | no | `production` in the image | `production` sets the `Secure` flag on cookies. Any other value (e.g. `development`) drops it and logs a warning at boot, and also drops the `upgrade-insecure-requests` CSP directive and the HSTS header so the UI loads over plain HTTP; that is only needed when Tegata is reached over plain HTTP on a non-localhost address |

By default Tegata trusts exactly one proxy hop for `X-Forwarded-For`, so `req.ip` under your
reverse proxy is the client's address — which is what the login fence judges. With no proxy in
front it is the socket address. Behind more than one hop (Cloudflare, or Nginx Proxy Manager plus
Tailscale), set `TRUST_PROXY` to the hop count or to the addresses of your proxies. A wrong value
changes who the fence admits: too low and `req.ip` is an inner proxy, which may sit on a private
address and let everyone in; too high lets a caller spoof their address with their own
`X-Forwarded-For`. With no proxy in front, set `TRUST_PROXY=0`.

### Tuning password hashing

Tegata hashes the passwords it writes to the users file with argon2id, by default 64 MiB of memory, 3 iterations and 4 lanes. On a Raspberry Pi or a small VPS that can make creating users and redeeming invites slow, or run out of memory under concurrency; lower `ARGON2_MEMORY_KIB`, `ARGON2_ITERATIONS` and `ARGON2_PARALLELISM` to suit the host (for example `19456`, `2`, `1`). See [Authelia's argon2 guidance](https://www.authelia.com/reference/guides/passwords/#argon2) for how to choose values. Changing them only affects hashes generated afterwards: existing hashes keep their own parameters and still verify. The break-glass admin hash is only ever verified, so it is unaffected.

### Dashboard widget

`GET /api/status` exists for the [gethomepage](https://gethomepage.dev) `customapi` widget. It is
off (404) until you set `STATUS_ENDPOINT_TOKEN`; then every request needs that token, otherwise it
is a 401. The response is `{ totalUsers, pendingInvites, authelia: { ageHours, ok } }`, where
`ageHours` is the hours since the Authelia users database was last modified. `ok` is `false`
when that file is missing, and also when it exists but Tegata cannot use it (unreadable, empty,
invalid YAML or without a `users` mapping, the same check `/api/health` applies to an existing
file). In that second case every write is refused and `totalUsers` does not reflect the real
file. `ageHours` is `null` only
when the file is missing or cannot be stat'ed, so key off `ok` before formatting the age. The
`customapi` widget can send headers, so prefer the bearer header over `?token=` (query strings end
up in proxy logs):

```yaml
- Tegata:
    widget:
      type: customapi
      url: https://tegata.example.com/api/status
      headers:
        Authorization: Bearer {{HOMEPAGE_VAR_TEGATA_STATUS_TOKEN}}
      mappings:
        - field: totalUsers
          label: Users
        - field: pendingInvites
          label: Pending invites
```

## Development

```sh
pnpm install
pnpm dev          # backend on :3000, frontend with HMR on :5173, shared package in watch
pnpm test
pnpm typecheck
pnpm lint
pnpm build
pnpm boot-check   # boots backend/dist/main.js, probes /api/health like CI and the image do, then checks SIGTERM stops it cleanly
```

`pnpm dev` needs the two required variables and a users file to point at; a `.env` in
`backend/` is read. `docker-compose.dev.yml` builds the image and runs it on `:3100` against a
gitignored `dev-authelia-config/` directory instead.

### Layout

```
backend/   NestJS API, serves the built frontend; owns the users file and the SQLite store
frontend/  Vue 3 + Vite admin UI, plus the public invite and reset pages
shared/    @tegata/shared — the wire types both sides import
docs/adr/  decision records
site/      the landing page: plain HTML, CSS and JS, deployed to GitHub Pages as it stands
```

`backend/CONTEXT.md` and `frontend/CONTEXT.md` define the vocabulary the code uses: Authelia
Users Database, Enabled-Count Guard, Break-Glass Fence, Out-of-Band Edit, Group Seeding,
Membership Projection and the rest. Read them before reading the code.

### The shared package

`shared/` is `@tegata/shared`, the one place a wire shape lives when both the backend and the
frontend need it — the access-preview response, the `Invite` row, the 409 a group delete
answers while something still names the group. Only a shape that crosses the wire unchanged
goes in; a type only one side reads stays in its module, and the package has no runtime
dependencies. Both sides depend on it with `workspace:*` and import its built `dist/`, so
after editing `shared/src/` run `pnpm build:shared` (every root script does so first, and
`pnpm dev` keeps a watch on it). The Dockerfile builds it before either side and `pnpm deploy`
copies its `dist/` into the backend's production tree.

## API

Every route except the public ones requires an admin session; the self-service routes accept
either role.

| Area | Routes |
|---|---|
| Auth | `GET /api/auth/methods`, `POST /api/auth/login` (fenced, 5/min), `POST /api/auth/logout`, `GET /api/auth/check` (the Session Role and `username`, `null` for a native login), `GET /api/auth/oidc/login`, `GET /api/auth/oidc/callback` |
| Users | `GET/POST /api/users`, `PATCH/DELETE /api/users/:username` |
| Groups | `GET/POST /api/groups`, `PATCH/DELETE /api/groups/:name`, `GET /api/access-preview` |
| Bundles | `GET/POST /api/bundles`, `PATCH/DELETE /api/bundles/:name` |
| Invites | `GET/POST /api/invites`, `DELETE /api/invites/:id`, `POST /api/invites/:id/send`, public `GET /api/invites/:token/validate` and `POST /api/invites/:token/redeem` |
| Reset tokens | `GET/POST /api/reset-tokens`, `DELETE /api/reset-tokens/:id`, `POST /api/reset-tokens/:id/send`, public validate and redeem under `/api/reset-tokens/:token` |
| Self-service | `GET/PATCH /api/profile` (the caller's own `username`, `displayname`, `email`; needs an SSO session), `POST /api/profile/password` |
| Integrity | `GET /api/users/database-integrity`, `POST /api/users/database-integrity/accept-baseline` |
| Infra | `GET /api/health`, `GET /api/status` (a user/invite summary for a dashboard widget; 404 unless `STATUS_ENDPOINT_TOKEN` is set), `GET /metrics`, `GET/POST /api/control/log-level` |

## Author

Made by [Janis Walliser (PhyberApex)](https://phyberapex.de).

## License

MIT — see [LICENSE](LICENSE).
