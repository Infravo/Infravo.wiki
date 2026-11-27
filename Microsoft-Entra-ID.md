# Microsoft Entra ID

**English** · [Deutsch](Microsoft-Entra-ID-de)

Register an app in Entra as a **web application for a single tenant**. The web redirect URI must be exactly:

```text
http://localhost:8000/infravo/oauth/callback/microsoft
```

The app uses OpenID Connect and the delegated Microsoft Graph permission `User.Read`. Enter the real values in your local `.env`; the template deliberately contains no credentials:

```dotenv
ENTRA_ENABLED=true
ENTRA_TENANT_ID=
ENTRA_CLIENT_ID=
ENTRA_CLIENT_SECRET=
ENTRA_REDIRECT_URI="${APP_URL}/infravo/oauth/callback/microsoft"
```

Then run `./vendor/bin/sail artisan config:clear` and `docker compose restart laravel.test queue scheduler`. The tenant must be a concrete tenant UUID; `common` and `organizations` are not accepted. Always open the browser via the configured `APP_URL` so the session survives the callback.

Link an existing local account explicitly to the **immutable Entra user object ID**:

```sh
./vendor/bin/sail artisan infravo:link-sso --user=USER_ID --provider=microsoft --subject=ENTRA_USER_OBJECT_ID
```

Replace the user ID and object ID with the real IDs. The link stores provider, tenant issuer and external ID uniquely. An existing link is never overwritten. A matching e-mail address does not create a link; SSO never creates accounts or roles automatically. SSO checks the same explicit panel roles as the local sign-in. OAuth state checking stays enabled. Access tokens are not stored.

**Profile pictures:** when Entra is enabled, the user's own picture is taken over at SSO sign-in (permission `User.Read`, which sign-in needs anyway). For the daily sync of all users (`php artisan entra:sync-photos`, 02:45, or "Sync profile pictures now" in the Entra settings), the app registration also needs the application permission `ProfilePhoto.Read.All` (or `User.Read.All`) with admin consent. Users without a picture get locally generated initials avatars; pictures are stored privately by the application and only available to signed-in users.

Without an enabled, complete provider configuration there is no SSO button, and the OAuth endpoints return 404. More providers can be added later via Socialite, `config/services.php`, the provider list in the panel and a fixed issuer.

The real end-to-end Entra sign-in has not been tested without a real tenant/client configuration. Callback, state, linking and authorization logic are tested with mocked provider responses.
