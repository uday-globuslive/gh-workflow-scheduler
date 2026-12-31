# Entra ID SSO with Azure Container Apps

This guide configures the scheduler for Microsoft Entra ID single sign-on (SSO) using Azure Container Apps Authentication (Easy Auth). APIM can remain in front of the Container App, but it is optional for SSO.

## How authentication works

The request flow is:

```text
Browser -> APIM (optional) -> Container Apps Authentication -> Flask app
```

Container Apps redirects unauthenticated browser requests to Entra ID, manages the authenticated session, and supplies the authenticated principal to the app. In `AUTH_MODE=entra`, the app uses the principal headers supplied by Container Apps rather than its local username/password form. CSRF protection and the app's signed session cookie remain in use.

The app's current Entra mode expects to run behind Container Apps Authentication. APIM by itself is not a substitute for this handoff: a JWT-validation policy checks a token, but the app must still receive a trusted user identity. Do not store or replay the app's shared administrator credentials in APIM.

## Configure Container Apps Authentication

1. In the Azure portal, open the Container App and go to **Settings > Authentication**.
2. Add **Microsoft Entra ID** as an identity provider. Create or select an app registration and configure its supported account type for your tenant.
3. Configure the Entra redirect URI required by Container Apps. The callback path is `/.auth/login/aad/callback`. Use the public hostname users visit; if APIM is in front, verify the redirect URI generated for that hostname and ensure APIM forwards `/.auth/*` paths to Container Apps.
4. Set access to **Require authentication**. For browser requests that are not authenticated, select the redirect to Microsoft Entra ID (HTTP 302). This prevents anonymous requests from reaching the app.
5. Save the authentication settings and confirm the Container App's ingress uses HTTPS.

Container Apps Authentication must protect the path that serves the app. Do not expose a route or port that bypasses it.

## Restrict sign-in to an Entra group

Adding a group under **Users and groups** assigns that group to the enterprise application, but assignment alone does not necessarily block other tenant users. Require assignment separately:

1. In the Microsoft Entra admin center, go to **Identity > Applications > Enterprise applications > All applications**.
2. Select the enterprise application/service principal used by the Container App's authentication provider. This is separate from the Container App's **Authentication** page and from the app registration.
3. Under **Manage**, open **Properties** and set **Assignment required?** to **Yes**, then save.
4. Under **Users and groups**, assign the intended security group (or specific users). Verify that the group assignment is for the same enterprise application/service principal configured for the Container App.

If **Assignment required?** is not visible, verify that you opened the enterprise application rather than **App registrations**, and that your account has permission to manage its properties. An application owner or Cloud Application Administrator can make the change.

The app currently gives all authenticated users the same access: they can view, create, edit, run, and delete jobs. Entra group assignment controls who can enter; it does not create separate viewer and administrator roles in the app.

## Configure the app

Set these environment variables on the Container App's active revision:

```text
AUTH_MODE=entra
SECRET_KEY=<a long, random value used to sign Flask sessions>
SECURE_COOKIES=true
```

Also configure the database and provider tokens required by your jobs. `ADMIN_PASSWORD` is not required and is not used in Entra mode. Do not put an app administrator password in APIM as a substitute for SSO.

`AUTH_MODE` is an application setting, not an Entra or APIM setting:

- `AUTH_MODE=local` (the default) keeps the local username/password login. Use this for local development or deployments not using Container Apps Authentication.
- `AUTH_MODE=entra` disables local password login and uses the identity headers provided by Container Apps Authentication. Set it only after the Container App authentication provider is configured.

Changing the Container App environment variables creates or updates a revision. Ensure the revision with `AUTH_MODE=entra` is active after deployment.

## APIM considerations

APIM is optional for this SSO flow. If it is retained as the public entry point:

- Forward the `/.auth/*` sign-in, callback, and sign-out paths to Container Apps without rewriting them.
- Configure and verify the Entra callback URI against the hostname users actually visit.
- Keep Container Apps Authentication enabled with **Require authentication**; do not rely on APIM storing or replaying the Flask app's local credentials.
- Do not allow another route to reach the app while bypassing Container Apps Authentication.

## Verify the setup

1. Open the public application URL in a private/incognito browser session. It should redirect to Entra ID instead of showing the Flask username/password form.
2. Sign in as a user assigned to the enterprise application. The scheduler should open without asking for the local app password.
3. Sign in as an unassigned user. With **Assignment required?** set to **Yes**, that user should be denied by Entra.
4. Use the app's **Log out** action. It clears the app session and redirects through the Container Apps sign-out endpoint.

If the Flask username/password form still appears, check that `AUTH_MODE=entra` is set on the active Container App revision. If users outside the assigned group can sign in, check **Assignment required?** on the correct enterprise application. If sign-in returns a redirect URI error, compare the Entra redirect URI with the callback URL and public hostname used by the browser.

## References

- [Authentication and authorization in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/authentication)
- [Restrict an app to a set of users](https://learn.microsoft.com/en-us/entra/identity-platform/howto-restrict-your-app-to-a-set-of-users)
- [Assign users and groups to an enterprise application](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/assign-user-or-group-access-portal)
