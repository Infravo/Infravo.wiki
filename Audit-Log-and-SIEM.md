# Audit log (ISO 27001 / NIS2)

**English** · [Deutsch](Audit-Log-und-SIEM-de)

Under **Settings → Logs → Audit log** (permissions `ViewAny`, `View`, `Export`, `Verify` on `AuditLog`; super admins only by default) there is a tamper-proof log, separate from the editable "change log". It records sign-ins, failed attempts and lockouts, role and permission changes, every data change (taken over from the change log, with credentials masked), changes to the settings (field names only), CSV exports, directory syncs and viewing, exporting and verifying the audit log itself. Audit entries are always written in English, whatever the interface language.

Protection in four layers:

1. **Separate schema and user.** In production the application writes through the connection `mysql_audit` into the schema `infravo_audit` with a user that only has `INSERT` and `SELECT`. The application's normal database user has no access there. Without `AUDIT_DB_CONNECTION` (tests, simple installations) the table lives in the main database and only layers 2 to 4 protect it.
2. **Triggers** `BEFORE UPDATE` and `BEFORE DELETE` reject every change.
3. **Hash chain.** Every entry carries a sequence number and an HMAC-SHA256 over its content and the previous entry's hash. The key `AUDIT_HMAC_KEY` is in `.env`, not in the database. `audit:verify` (daily at 03:30 and in the interface under "Verify integrity") finds changed, missing and reordered entries.
4. **SIEM copy** (see below) as independent evidence.

Database setup (once, after `migrate`; `infravo:configure-local` generates the password and the key):

```sh
docker compose exec -T laravel.test php artisan audit:provision | docker compose exec -T mysql sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD"'
```

Limits: whoever owns the MySQL root account can change triggers and permissions. The hash chain makes that detectable but does not prevent it; deleting the most recent entries is only detected by comparing with the SIEM copy. In production, manage root access separately and enable the SIEM. Entries are never deleted; the retention period (usually 1 to 3 years, per your ISMS policy) determines when older periods are archived.

## Forwarding to Wazuh

**Settings → Integrations → SIEM (Wazuh)**: server, port, protocol (UDP, TCP or TLS) and format. Every entry is sent as a syslog line with JSON (application `infravo`, facility `local0`). Progress is only stored after a successful send; after an outage, sending resumes from the last confirmed entry (at least once; duplicates can be recognized by `seq` and `hash`). The scheduler checks every minute; manually: `php artisan audit:forward`.

On the Wazuh manager, enable syslog reception in `ossec.conf` (UDP or TCP only; for TLS put an rsyslog in front):

```xml
<remote>
  <connection>syslog</connection>
  <port>514</port>
  <protocol>tcp</protocol>
  <allowed-ips>IP-OF-THE-INFRAVO-SERVER</allowed-ips>
</remote>
```

Example rules for `/var/ossec/etc/rules/infravo_rules.xml` (the JSON decoder provides the fields `event`, `severity`, `actor.email` and `srcip`):

```xml
<group name="infravo,">
  <rule id="100100" level="3">
    <decoded_as>json</decoded_as>
    <field name="app">infravo</field>
    <description>Infravo audit: $(description)</description>
  </rule>
  <rule id="100101" level="8">
    <if_sid>100100</if_sid>
    <field name="severity">warning</field>
    <description>Infravo audit warning: $(event)</description>
  </rule>
  <rule id="100102" level="12">
    <if_sid>100100</if_sid>
    <field name="event">audit.integrity_failed</field>
    <description>Infravo audit log: integrity violation detected</description>
  </rule>
</group>
```

The rules and the real transfer to a Wazuh manager have not been tested without access to your instance; format, delivery and resuming after an outage are tested with a local test receiver.
