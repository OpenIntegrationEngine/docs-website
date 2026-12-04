---
title: Migrating from BridgeLink™
description: The extra steps when moving a BridgeLink server onto OIE, and what does not come across
---

# Migrating from BridgeLink™

Follow [Migrating from Mirth Connect](./migrating_from_mirth_connect.md) and its platform pages with BridgeLink in
place of Mirth, and add the two steps below. Paths are those of the [Linux](./migrating_linux.md) page.

::: warning BridgeLink after 26.12.0
BridgeLink releases after 26.12.0 may change the database in ways these steps do not cover.
:::

## Reset the schema version

BridgeLink records its own version in the `SCHEMA_INFO` table. OIE 4.7.0 does not recognize it, logs
`Failed to migrate database schema` with an error that the `TRANSPORT` table does not exist, and does not start.

BridgeLink's tables match those of Mirth Connect 4.5.2, the release BridgeLink started from. After
[step 8](./migrating_linux.md#_8-copy-the-application-data) of the Linux page and before
[step 10](./migrating_linux.md#_10-start-oie-then-deploy), set the recorded version to 4.5.2:

```sql
UPDATE SCHEMA_INFO SET VERSION = '4.5.2';
```

OIE then migrates from 4.5.2 when it starts.

On an external database, run it with the database's own client.

On Derby, run it on the copy in `/opt/oie/appdata/` with the Derby tool in the OIE installation from step 1, as `oie`
so the database files stay owned by that account:

```bash
cd /opt/oie
sudo -u oie /opt/oie/jre/bin/java -cp '/opt/oie/server-lib/database/*' org.apache.derby.tools.ij
```

At the `ij>` prompt:

```text
connect 'jdbc:derby:appdata/mirthdb';
UPDATE SCHEMA_INFO SET VERSION = '4.5.2';
exit;
```

::: warning Derby databases from BridgeLink 26.3.0 and later
BridgeLink 26.3.0 and later ship Derby 10.16 or 10.17. OIE 4.7.0 ships Derby 10.10, which cannot open a database a
newer Derby created or upgraded. The `ij` command above and the server both report
`has an incompatible format with the current version of the software` and the Derby version that created the
database. Copying `appdata/` does not migrate these databases.
:::

## Remap the Source and Type columns

BridgeLink 4.5.4 and later map the default `SOURCE` and `TYPE` metadata columns to `message_source` and
`message_type`. OIE sets `mirth_source` and `mirth_type`, so new messages on those channels have empty Source and
Type columns. Messages BridgeLink processed keep theirs.

In [step 10](./migrating_linux.md#_10-start-oie-then-deploy), after OIE starts and before you deploy, open each
channel's **Summary** tab. Under **Custom Metadata**, change the **Variable Mapping** `message_source` to
`mirth_source` and `message_type` to `mirth_type`.

## What does not come across

OIE does not include BridgeLink's bundled plugins or the plugins Innovar Healthcare sells for BridgeLink. BridgeLink's
bundled plugins declare BridgeLink version numbers, so OIE 4.7.0 does not load them. See
[Extension compatibility](./migrating_from_mirth_connect.md#extension-compatibility).

Their tables, such as `lookup_group` and `message_statistics_timeseries`, stay in the database. OIE ignores them.

Community alternatives:

| BridgeLink | Community plugin |
|---|---|
| Lookup Table Management System | [OIE Cache Manager](https://github.com/diridium-com/oie-cache-manager) |
| Version History Plugin | [Simple Channel History](https://github.com/diridium-com/simple-channel-history) |
| Message Trends Management System | [OIE Sentinel](https://github.com/gibson9583/oie-sentinel) |
| SSO with OIDC or Amazon Cognito | [OIDC Authentication](https://github.com/gibson9583/oie-oidc-auth) |
| Advanced access control with MFA | [Role-Based Access Control](https://github.com/diridium-com/role-based-access-control), [TOTP MFA](https://github.com/gibson9583/oie-totp-plugin) |
| SSL certificate management | [TLS Manager](https://github.com/NovaMap-Health/tls-manager-plugin) |
| AI Assistant | [AI Assistant](https://github.com/matthydehoog/Claude-plugin-Eclipse-OIE) |

*BridgeLink is a trademark of Innovar Healthcare Systems Group, Inc. Mirth is a registered trademark of NXGN
Management, LLC. Neither company is affiliated with, endorses, or sponsors this project.*
