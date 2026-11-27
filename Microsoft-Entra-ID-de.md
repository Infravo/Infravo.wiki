# Microsoft Entra ID

[English](Microsoft-Entra-ID) · **Deutsch**

In Entra eine App als **Web-Anwendung für einen einzelnen Tenant** registrieren. Die Web-Redirect-URI muss exakt lauten:

```text
http://localhost:8000/infravo/oauth/callback/microsoft
```

Die App verwendet OpenID Connect und die delegierte Microsoft-Graph-Berechtigung `User.Read`. In der lokalen `.env` die tatsächlichen Werte eintragen; die Vorlage enthält bewusst keine Zugangsdaten:

```dotenv
ENTRA_ENABLED=true
ENTRA_TENANT_ID=
ENTRA_CLIENT_ID=
ENTRA_CLIENT_SECRET=
ENTRA_REDIRECT_URI="${APP_URL}/infravo/oauth/callback/microsoft"
```

Danach `./vendor/bin/sail artisan config:clear` und `docker compose restart laravel.test queue scheduler` ausführen. Der Tenant muss eine konkrete Tenant-UUID sein; `common` und `organizations` werden nicht akzeptiert. Den Browser immer über die konfigurierte `APP_URL` öffnen, damit die Sitzung beim Callback erhalten bleibt.

Ein bereits lokal angelegtes Konto ausdrücklich mit der **unveränderlichen Entra-Benutzer-Objekt-ID** verknüpfen:

```sh
./vendor/bin/sail artisan infravo:link-sso --user=BENUTZER_ID --provider=microsoft --subject=ENTRA_BENUTZER_OBJEKT_ID
```

Benutzer-ID und Objekt-ID durch die echten IDs ersetzen. Die Verknüpfung speichert Provider, Tenant-Issuer und externe ID eindeutig. Ein bestehender Link wird nicht überschrieben. E-Mail-Gleichheit erzeugt keine Verknüpfung; weder Konten noch Rollen werden bei SSO automatisch angelegt. SSO prüft dieselben expliziten Panel-Rollen wie die lokale Anmeldung. OAuth-State-Prüfung bleibt aktiviert. Zugriffstokens werden nicht gespeichert.

**Profilbilder:** Ist Entra aktiv, wird bei der SSO-Anmeldung das eigene Bild übernommen (Berechtigung `User.Read`, wird ohnehin für die Anmeldung gebraucht). Für den täglichen Abgleich aller Benutzer (`php artisan entra:sync-photos`, 02:45 Uhr, oder „Profilbilder jetzt abgleichen“ in den Entra-Einstellungen) braucht die App-Registrierung zusätzlich die Anwendungsberechtigung `ProfilePhoto.Read.All` (oder `User.Read.All`) mit Administratorzustimmung. Benutzer ohne Bild erhalten lokal erzeugte Initialen-Avatare; Bilder liegen privat im Speicher der Anwendung und sind nur für angemeldete Benutzer abrufbar.

Ohne aktivierte, vollständige Provider-Konfiguration erscheint kein SSO-Button und die OAuth-Endpunkte antworten mit 404. Weitere Provider können später über Socialite, `config/services.php`, die Provider-Liste im Panel und einen festen Issuer ergänzt werden.

Die reale Entra-End-to-End-Anmeldung ist ohne echte Tenant-/Client-Konfiguration noch nicht geprüft. Callback-, State-, Verknüpfungs- und Berechtigungslogik werden mit gemockten Provider-Antworten getestet.
