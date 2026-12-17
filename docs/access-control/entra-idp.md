# Microsoft Entra ID IDP Plugin

:::info[Enterprise Feature]{className="enterprise-badge"}
This feature is available exclusively in the **Enterprise edition** of the Radicalbit AI Gateway. [Contact sales](mailto:sales@radicalbit.ai) for licensing information.
:::

The Microsoft Entra ID IDP plugin integrates the gateway with [Microsoft Entra ID](https://learn.microsoft.com/entra/identity/) (formerly Azure Active Directory): users, groups and service principals are synchronized from Microsoft Graph, users sign in to the admin interface with their Entra ID account, and the gateway checks Entra ID access tokens itself.

It behaves like the [Keycloak IDP Plugin](./keycloak-idp.md): same roles, same sync jobs, same users and project APIs. Only the identity provider changes.

---

## Enabling the Plugin

```bash
export ENABLED_PLUGINS="entra_idp,registry_oidc_auth"
```

When enabled, the plugin:

- Registers middleware that validates Entra ID access tokens and enforces ACL rules
- Replaces the default API key validator with one that accepts both gateway API keys and Entra ID access tokens
- Starts background sync jobs for users, groups, and keys, and runs both once when the gateway starts

:::warning
`entra_idp` and `keycloak_idp` share the gateway's user tables: enable only one of them. The gateway refuses to start with both.
:::

---

## Environment Variables

| Variable | Required | Default | Description |
|---|---|---|---|
| `ENTRA_IDP_TENANT_ID` | Yes | — | Directory (tenant) ID |
| `ENTRA_IDP_CLIENT_ID` | Yes | — | Application (client) ID of the gateway's app registration |
| `ENTRA_IDP_CLIENT_SECRET` | Yes | — | The client secret's **Value** |
| `ENTRA_IDP_TOKEN_AUDIENCES` | No | client ID and `api://<client ID>` | Comma-separated audiences an access token may have |
| `ENTRA_IDP_IMPORT_CRON` | No | `*/5 * * * *` | Cron schedule for group and key synchronization |
| `ENTRA_IDP_IMPORT_GROUPS` | No | — | Comma-separated Entra ID group display names to import, `*` for all |
| `ENTRA_IDP_RBAC_CRON` | No | `*/5 * * * *` | Cron schedule for user RBAC synchronization |
| `ENTRA_IDP_RBAC_GROUPS` | No | — | Groups whose members are synced as gateway users |
| `ENTRA_IDP_RBAC_ADMIN_GROUPS` | No | — | Groups whose members receive the ADMIN role |

Groups are named by their **display name**; spaces around it are ignored. Two groups with the same display name are both taken.

### OIDC Plugin Settings

The [OIDC Plugin](./oidc.md) uses the same app registration for the admin interface login:

| Variable | Value |
|---|---|
| `OIDC_CLIENT_ID` | the client ID |
| `OIDC_SECRET_KEY` | the client secret's **Value** |
| `OIDC_SERVER_METADATA_URL` | `https://login.microsoftonline.com/<tenant ID>/v2.0/.well-known/openid-configuration` |
| `OIDC_SCOPE` | `openid profile email offline_access api://<client ID>/access` |

The scope must include the gateway's own API (`api://<client ID>/access`), so the access token is one the gateway can check, and `offline_access`, so Entra ID issues a refresh token.

---

## How Entra ID Maps to the Gateway

| Gateway | Microsoft Entra ID |
|---|---|
| Imported group, RBAC group | Group, by display name |
| User | User member of a group; username is the `userPrincipalName` |
| Service account | Service principal member of a group, named by its application (client) ID |
| A user's groups | Their groups among the imported ones |
| Token check | Signature against the tenant's keys, issuer, audience and expiry |

Members of nested groups are not synced. The gateway groups and API keys created by the sync are owned by `entra` and are read-only in the UI, like those of any identity provider.

---

## Creating the App Registration in Azure

One app registration serves both the sync (Microsoft Graph) and the admin interface login. Create a dedicated one for the gateway: the steps below change its token version and permissions. The examples use `http://localhost:9000`; replace it with the gateway's address.

### 1. Register the App

1. In the Azure portal, open **Microsoft Entra ID** → **App registrations** → **New registration**.
2. **Name**: for example `ai-gateway`.
3. **Supported account types**: *Accounts in this organizational directory only (Single tenant)*.
4. **Redirect URI**: platform **Web**, `http://localhost:9000/auth/callback`.
5. **Register**.

From **Overview**, copy the **Application (client) ID** and the **Directory (tenant) ID**.

### 2. Authentication

1. **Authentication** → under **Web**, `http://localhost:9000/auth/callback` is already there.
2. **Add URI**: `http://localhost:9000`, where the browser comes back after logout.
3. Leave *Access tokens* and *ID tokens* (implicit grant) off. **Save**.

:::tip
Entra ID accepts plain `http` redirect URIs for `localhost` only. Use `https` everywhere else.
:::

### 3. Client Secret

1. **Certificates & secrets** → **Client secrets** → **New client secret**.
2. Pick a description and an expiry, then **Add**.
3. Copy the **Value** column at once: it is not shown again.

:::warning
The **Secret ID** next to it is not the secret. Entra ID refuses it with `AADSTS7000215: Invalid client secret provided`.
:::

### 4. Expose an API

1. **Expose an API** → next to **Application ID URI**, **Add**: accept `api://<client ID>` and save.
2. **Add a scope**:
   - **Scope name**: `access`
   - **Who can consent**: *Admins and users*
   - **Admin consent display name** and **description**: for example "Access AI Gateway"
   - **State**: *Enabled*
3. **Add scope**.

### 5. v2 Access Tokens

1. Open **Manifest**.
2. Set `"requestedAccessTokenVersion": 2` (in the legacy manifest, `"accessTokenAcceptedVersion": 2`) instead of `null` or `1`.
3. **Save**.

Without it, access tokens are v1 tokens issued by `sts.windows.net`, and the gateway refuses them.

### 6. Microsoft Graph Permissions

1. **API permissions** → **Add a permission** → **Microsoft Graph** → **Application permissions** (not *Delegated*).
2. Select `GroupMember.Read.All` and `User.Read.All` → **Add permissions**.
3. **Grant admin consent for &lt;tenant&gt;** and confirm: both rows must show the green "Granted" mark.

The delegated `User.Read` permission, present by default, can stay.

### 7. Groups

In **Microsoft Entra ID** → **Groups**, note the exact display name of the groups to use:

- an admin group (`ENTRA_IDP_RBAC_ADMIN_GROUPS`): its members are gateway ADMINs;
- other RBAC groups (`ENTRA_IDP_RBAC_GROUPS`): their members are gateway users with no role until an ADMIN assigns one;
- import groups (`ENTRA_IDP_IMPORT_GROUPS`): each becomes a gateway group, and its members get an API key.

To let an application in, add its service principal to a group like a user.

---

## Configuration Example

```bash
export ENABLED_PLUGINS="entra_idp,registry_oidc_auth,audit_log"

export ENTRA_IDP_TENANT_ID="<tenant ID>"
export ENTRA_IDP_CLIENT_ID="<client ID>"
export ENTRA_IDP_CLIENT_SECRET="<client secret value>"
export ENTRA_IDP_IMPORT_GROUPS="ai-gateway-developers,ai-gateway-admins"
export ENTRA_IDP_RBAC_GROUPS="ai-gateway-developers"
export ENTRA_IDP_RBAC_ADMIN_GROUPS="ai-gateway-admins"

export OIDC_CLIENT_ID="$ENTRA_IDP_CLIENT_ID"
export OIDC_SECRET_KEY="$ENTRA_IDP_CLIENT_SECRET"
export OIDC_SERVER_METADATA_URL="https://login.microsoftonline.com/$ENTRA_IDP_TENANT_ID/v2.0/.well-known/openid-configuration"
export OIDC_SCOPE="openid profile email offline_access api://$ENTRA_IDP_CLIENT_ID/access"
```

---

## Sync Operations

The plugin runs the same two background jobs as the Keycloak plugin, reading Microsoft Graph:

- **Group and Key Sync** — imports the groups in `ENTRA_IDP_IMPORT_GROUPS` as gateway groups, with an API key for each member, and removes the ones no longer imported. Controlled by `ENTRA_IDP_IMPORT_CRON`.
- **User RBAC Sync** — syncs the members of `ENTRA_IDP_RBAC_GROUPS` and `ENTRA_IDP_RBAC_ADMIN_GROUPS` as gateway users; members of an admin group receive the **ADMIN** role. Controlled by `ENTRA_IDP_RBAC_CRON`.

Both jobs also run once when the gateway starts, in the background, so users can sign in without waiting for the first scheduled run. Microsoft Graph lists the members of a group before they ever sign in, so they are in the gateway before their first login.

---

## Token-Based API Authentication

The gateway's OpenAI-compatible endpoints accept an Entra ID access token issued for the gateway's API (`api://<client ID>/access`), as an alternative to a gateway API key:

```bash
curl -X POST http://gateway:9000/v1/chat/completions \
  -H "Authorization: Bearer <entra-id-access-token>" \
  -H "Content-Type: application/json" \
  -d '{"model": "my-project/my-route", "messages": [{"role": "user", "content": "Hello"}]}'
```

:::warning
Service principals cannot call the gateway with their Entra ID token yet: a client-credentials token carries no username, so the gateway refuses it. Give them a gateway API key instead. The [Enterprise SDK](../sdk/enterprise.md) signs in with Keycloak only.
:::

---

## Troubleshooting

| Symptom | Cause |
|---|---|
| `AADSTS500011: The resource principal named api://… was not found` at login | No Application ID URI, or no `access` scope ([step 4](#4-expose-an-api)) |
| `AADSTS50011` (redirect URI mismatch) at login | The callback URI is missing or mistyped ([steps 1–2](#1-register-the-app)) |
| `AADSTS7000215: Invalid client secret provided`; the sync fails with `401` on the token endpoint | The Secret ID was used instead of the Value ([step 3](#3-client-secret)) |
| The sync fails with `403 Forbidden` on `https://graph.microsoft.com/v1.0/groups` | Delegated instead of application permissions, or no admin consent ([step 6](#6-microsoft-graph-permissions)) |
| The login keeps going back to Entra ID | v1 access tokens ([step 5](#5-v2-access-tokens)), or the user is in no RBAC group |
| A group is not synced | Its display name differs from the configured one |

---

## Next Steps

- **[OIDC Plugin](./oidc.md)** — Configure SSO authentication for the admin interface
- **[Keycloak IDP Plugin](./keycloak-idp.md)** — The Keycloak alternative
- **[Access Control Overview](./index.md)** — Review the roles and architecture
