# Setting Up Authentication

This guide walks you through configuring OAuth authentication for TMI with Google, GitHub, and Microsoft identity providers. For an overview of how authentication works in TMI (including OAuth flows, client credentials, and JWT tokens), see [[Authentication]]. For general architecture context, see [[Architecture-and-Design]].

## Overview

TMI uses OAuth 2.0 for authentication. You can enable one or more of the following providers:

- **Google OAuth** -- Google accounts and Google Workspace
- **GitHub OAuth** -- GitHub personal and organization accounts
- **Microsoft OAuth** -- Microsoft accounts (personal, work, and school)

### Authentication Flow

TMI implements the OAuth 2.0 Authorization Code flow with PKCE (Proof Key for Code Exchange). Here is the step-by-step sequence:

1. The user clicks the login button in the web app.
2. The web app generates a PKCE code verifier and code challenge.
3. The web app redirects to the TMI server at `/oauth2/authorize`, passing `code_challenge`, `code_challenge_method=S256`, `client_callback`, and `idp` parameters.
4. The TMI server stores the PKCE challenge and redirects to the OAuth provider.
5. The user authenticates with the provider.
6. The provider redirects back to the TMI server at `/oauth2/callback` with an authorization code.
7. The TMI server binds the PKCE challenge to the authorization code and redirects back to the web app's `client_callback` with the code and state.
8. The web app exchanges the authorization code and `code_verifier` at the TMI server's `/oauth2/token` endpoint.
9. The TMI server validates the PKCE challenge, exchanges the code with the OAuth provider for user info, and issues JWT tokens.
10. The web app uses the JWT for subsequent API requests.

## Architecture

### OAuth Flow Diagram (PKCE)

```text
[User Browser]
     ↓ (1) Click login
[TMI Web App]
     ↓ (2) Generate PKCE code_verifier + code_challenge
     ↓ (3) Redirect to /oauth2/authorize?idp=...&code_challenge=...&client_callback=...
[TMI Server]
     ↓ (4) Store PKCE challenge, redirect to OAuth provider
[OAuth Provider (Google/GitHub/Microsoft)]
     ↓ (5) User authenticates
[OAuth Provider]
     ↓ (6) Redirect with auth code to /oauth2/callback
[TMI Server]
     ↓ (7) Bind PKCE challenge to auth code, redirect to client_callback
[TMI Web App]
     ↓ (8) POST /oauth2/token with code + code_verifier + grant_type=authorization_code
[TMI Server]
     ↓ (9) Validate PKCE, exchange code with provider, return JWT tokens
[TMI Web App]
     ↓ (10) Use JWT for API calls
[TMI Server]
```

### Components

| Component | Role |
| --------- | ---- |
| **Web Application** | Initiates the OAuth flow with PKCE and exchanges the authorization code for tokens |
| **TMI Server** | Manages PKCE challenges, handles OAuth callbacks, exchanges codes with providers, and issues JWT tokens |
| **OAuth Provider** | Authenticates users and provides user information |
| **Redis** | Stores PKCE challenges, OAuth state, refresh tokens, and the token blacklist |

For more detail on Redis usage, see [[Database-Setup]].

## Prerequisites

Before you set up authentication, confirm the following are in place:

- [ ] TMI server deployed and accessible (see [[Deploying-TMI-Server]])
- [ ] TMI web application deployed, for production redirect URIs (see [[Deploying-TMI-Web-Application]])
- [ ] Domain names configured for production
- [ ] SSL/TLS certificates installed (HTTPS is required for OAuth in production; see [[Certificate-Automation]])

## Google OAuth Setup

### Create OAuth Application

1. **Go to Google Cloud Console**
   - Navigate to [console.cloud.google.com](https://console.cloud.google.com/).
   - Create a new project or select an existing project.

2. **Create OAuth Credentials**
   - Go to "APIs & Services" > "Credentials".
   - Click "Create Credentials" > "OAuth client ID".
   - Choose "Web application".

3. **Configure the OAuth Consent Screen** (if not already done)
   - User Type: External (or Internal for Google Workspace).
   - App name: TMI Threat Modeling.
   - User support email: your-email@example.com.
   - Developer contact: your-email@example.com.
   - Scopes: `openid`, `profile`, `email`.

4. **Configure the Application**
   - Name: TMI Production.
   - Authorized JavaScript origins:
     - `https://tmi.example.com` (your web app domain)
     - `http://localhost:4200` (for development)
   - Authorized redirect URIs:
     - `https://tmi.example.com/oauth2/callback` (production)
     - `http://localhost:4200/oauth2/callback` (development)

5. **Get Credentials**
   - Copy the Client ID and Client Secret.
   - Save them for configuration.

### Google OAuth Configuration

#### TMI Server

**Environment Variables**:

```bash
OAUTH_PROVIDERS_GOOGLE_ENABLED=true
OAUTH_PROVIDERS_GOOGLE_CLIENT_ID=your-google-client-id.apps.googleusercontent.com
OAUTH_PROVIDERS_GOOGLE_CLIENT_SECRET=your-google-client-secret
```

**Configuration File** (`config-production.yml`):

```yaml
auth:
  oauth:
    callback_url: "https://api.tmi.example.com/oauth2/callback"
    providers:
      google:
        id: "google"
        name: "Google"
        enabled: true
        icon: "fa-brands fa-google"
        client_id: "${OAUTH_PROVIDERS_GOOGLE_CLIENT_ID}"
        client_secret: "${OAUTH_PROVIDERS_GOOGLE_CLIENT_SECRET}"
        authorization_url: "https://accounts.google.com/o/oauth2/auth"
        token_url: "https://oauth2.googleapis.com/token"
        userinfo:
          - url: "https://www.googleapis.com/oauth2/v3/userinfo"
            claims: {}  # Uses defaults: sub, email, name
        issuer: "https://accounts.google.com"
        jwks_url: "https://www.googleapis.com/oauth2/v3/certs"
        scopes: ["openid", "profile", "email"]
```

#### TMI Web Application

Configure the API URL in `src/environments/environment.prod.ts`:

```typescript
export const environment = {
  production: true,
  apiUrl: 'https://api.tmi.example.com',
  // Google OAuth handled by TMI server
};
```

### Testing Google OAuth

```bash
# Check provider availability
curl https://api.tmi.example.com/oauth2/providers

# Should include:
{
  "providers": [
    {"id": "google", "name": "Google", "icon": "google"}
  ]
}
```

## GitHub OAuth Setup

### Create OAuth Application

1. **Go to GitHub Settings**
   - Navigate to [github.com/settings/developers](https://github.com/settings/developers).
   - Click "OAuth Apps" > "New OAuth App".

2. **Configure the Application**
   - Application name: TMI Threat Modeling
   - Homepage URL: `https://tmi.example.com`
   - Application description: Collaborative threat modeling platform
   - Authorization callback URL: `https://tmi.example.com/oauth2/callback`

3. **Get Credentials**
   - Copy the Client ID.
   - Generate and copy the Client Secret.

### GitHub OAuth Configuration

#### TMI Server

**Environment Variables**:

```bash
OAUTH_PROVIDERS_GITHUB_ENABLED=true
OAUTH_PROVIDERS_GITHUB_CLIENT_ID=your-github-client-id
OAUTH_PROVIDERS_GITHUB_CLIENT_SECRET=your-github-client-secret
```

**Configuration File** (`config-production.yml`):

```yaml
auth:
  oauth:
    providers:
      github:
        id: "github"
        name: "GitHub"
        enabled: true
        icon: "fa-brands fa-github"
        client_id: "${OAUTH_PROVIDERS_GITHUB_CLIENT_ID}"
        client_secret: "${OAUTH_PROVIDERS_GITHUB_CLIENT_SECRET}"
        authorization_url: "https://github.com/login/oauth/authorize"
        token_url: "https://github.com/login/oauth/access_token"
        auth_header_format: "token %s"  # GitHub uses "token" not "Bearer"
        accept_header: "application/json"
        userinfo:
          # Primary user info
          - url: "https://api.github.com/user"
            claims:
              subject_claim: "id"
              name_claim: "name"
              picture_claim: "avatar_url"
          # Email info (separate endpoint)
          - url: "https://api.github.com/user/emails"
            claims:
              email_claim: "[0].email"  # First email in array
              email_verified_claim: "[0].verified"
        scopes: ["user:email"]
```

### Testing GitHub OAuth

```bash
# Verify provider is configured
curl https://api.tmi.example.com/oauth2/providers | jq '.providers[] | select(.id=="github")'

# Should return GitHub provider details
```

## Microsoft OAuth Setup

Microsoft OAuth is more complex than Google or GitHub because Microsoft supports different account types, each with its own endpoint. Choose the configuration that matches your needs.

### Create OAuth Application

1. **Go to the Azure Portal**
   - Navigate to [portal.azure.com](https://portal.azure.com/).
   - Go to "Azure Active Directory" > "App registrations".
   - Click "New registration".

2. **Configure the Application**
   - Name: TMI Threat Modeling
   - Supported account types -- choose based on your requirements:
     - **Personal Microsoft accounts only** -- for consumer accounts
     - **Accounts in any organizational directory** -- for work/school accounts
     - **Both personal and work/school accounts** -- for all Microsoft accounts

3. **Set the Redirect URI**
   - Platform: Web
   - Redirect URI: `https://tmi.example.com/oauth2/callback`

4. **Configure API Permissions**
   - Add the following permissions under Microsoft Graph > Delegated permissions:
     - `User.Read`
     - `openid`
     - `profile`
     - `email`
   - Grant admin consent if required by your organization.

5. **Create a Client Secret**
   - Go to "Certificates & secrets".
   - Click "New client secret".
   - Description: TMI Server.
   - Expires: choose an expiration period (recommended: 24 months).
   - Copy the secret value immediately -- it is shown only once.

6. **Get the Application ID**
   - Copy the Application (client) ID from the Overview page.

### Microsoft OAuth Configuration

Microsoft uses different endpoints depending on the account types you support. Choose the configuration that matches your Azure AD app registration.

#### Option 1: Personal Microsoft Accounts Only

**Environment Variables**:

```bash
OAUTH_PROVIDERS_MICROSOFT_ENABLED=true
OAUTH_PROVIDERS_MICROSOFT_CLIENT_ID=your-microsoft-client-id
OAUTH_PROVIDERS_MICROSOFT_CLIENT_SECRET=your-microsoft-client-secret
```

**Configuration File** (`config-production.yml`):

```yaml
auth:
  oauth:
    providers:
      microsoft:
        id: "microsoft"
        name: "Microsoft"
        enabled: true
        icon: "fa-brands fa-microsoft"
        client_id: "${OAUTH_PROVIDERS_MICROSOFT_CLIENT_ID}"
        client_secret: "${OAUTH_PROVIDERS_MICROSOFT_CLIENT_SECRET}"
        authorization_url: "https://login.microsoftonline.com/consumers/oauth2/v2.0/authorize"
        token_url: "https://login.microsoftonline.com/consumers/oauth2/v2.0/token"
        userinfo:
          - url: "https://graph.microsoft.com/v1.0/me"
            claims:
              subject_claim: "id"
              email_claim: "mail"  # Microsoft uses "mail" not "email"
              name_claim: "displayName"
              given_name_claim: "givenName"
              family_name_claim: "surname"
              email_verified_claim: "true"  # Literal - always verified
        issuer: "https://login.microsoftonline.com/consumers/v2.0"
        jwks_url: "https://login.microsoftonline.com/common/discovery/v2.0/keys"
        scopes: ["openid", "profile", "email", "User.Read"]
```

#### Option 2: All Microsoft Accounts (Personal + Work/School)

Use `/common/` endpoint:

```yaml
authorization_url: "https://login.microsoftonline.com/common/oauth2/v2.0/authorize"
token_url: "https://login.microsoftonline.com/common/oauth2/v2.0/token"
issuer: "https://login.microsoftonline.com/common/v2.0"
```

#### Option 3: Work/School Accounts Only

Use `/organizations/` endpoint:

```yaml
authorization_url: "https://login.microsoftonline.com/organizations/oauth2/v2.0/authorize"
token_url: "https://login.microsoftonline.com/organizations/oauth2/v2.0/token"
issuer: "https://login.microsoftonline.com/organizations/v2.0"
```

#### Option 4: Specific Azure AD Tenant

Use tenant-specific endpoint:

```yaml
authorization_url: "https://login.microsoftonline.com/{tenant-id}/oauth2/v2.0/authorize"
token_url: "https://login.microsoftonline.com/{tenant-id}/oauth2/v2.0/token"
issuer: "https://login.microsoftonline.com/{tenant-id}/v2.0"
```

> **Important**: The endpoint you choose **must** match the "Supported account types" setting in your Azure AD app registration. A mismatch causes authentication failures.

### Testing Microsoft OAuth

```bash
# Verify provider is configured
curl https://api.tmi.example.com/oauth2/providers | jq '.providers[] | select(.id=="microsoft")'

# Test authentication (will return redirect URL)
curl -X POST https://api.tmi.example.com/oauth2/token?idp=microsoft \
  -H "Content-Type: application/json" \
  -d '{"code":"test"}'
```

## Development vs. Production

### Development Configuration

For local development, use the following settings. See [[Getting-Started-with-Development]] for full development environment setup.

**TMI Server** (`config-development.yml`):

```yaml
auth:
  oauth:
    callback_url: "http://localhost:8080/oauth2/callback"
    providers:
      google:
        enabled: true
        client_id: "dev-client-id.apps.googleusercontent.com"
        client_secret: "dev-client-secret"
        # ... rest of config
```

**Authorized Redirect URIs** (in OAuth provider dashboards):

- Google: `http://localhost:4200/oauth2/callback`
- GitHub: `http://localhost:4200/oauth2/callback`
- Microsoft: `http://localhost:4200/oauth2/callback`

### Production Configuration

For production deployments, always use environment variables for secrets. See [[Configuration-Reference]] for the complete list of settings.

**TMI Server** (`config-production.yml`):

```yaml
auth:
  oauth:
    callback_url: "https://api.tmi.example.com/oauth2/callback"
    providers:
      # Use environment variables for secrets
      google:
        enabled: true
        client_id: "${OAUTH_PROVIDERS_GOOGLE_CLIENT_ID}"
        client_secret: "${OAUTH_PROVIDERS_GOOGLE_CLIENT_SECRET}"
```

**Authorized Redirect URIs** (in OAuth provider dashboards):

- All providers: `https://tmi.example.com/oauth2/callback`

## JWT Configuration

### Generate a Secure JWT Secret

Use either of these commands to generate a cryptographically random secret:

```bash
# Option 1: OpenSSL
openssl rand -base64 32

# Option 2: Python
python3 -c "import secrets; print(secrets.token_urlsafe(32))"
```

### Configure JWT Settings

**Environment Variables**:

```bash
JWT_SECRET=your-very-secure-random-secret-minimum-32-characters
JWT_EXPIRATION_SECONDS=3600  # 1 hour
JWT_SIGNING_METHOD=HS256
```

**Configuration File**:

```yaml
auth:
  jwt:
    secret: "${JWT_SECRET}"
    expiration_seconds: 3600  # 1 hour for access token
    signing_method: "HS256"
```

### JWT Token Structure

TMI issues two types of tokens:

**Access Token** (short-lived, default 1 hour):

```json
{
  "sub": "user-unique-id",
  "email": "user@example.com",
  "name": "User Name",
  "iss": "tmi-server",
  "aud": "tmi-api",
  "exp": 1699999999,
  "iat": 1699996399
}
```

**Refresh Token** (long-lived, default 30 days):

- Stored in the database.
- Used to obtain new access tokens without re-authenticating.
- Can be revoked individually.

For more on token security practices, see [[Security-Best-Practices]].

## Testing Authentication

### Manual Testing Flow

1. **Check available providers**

   ```bash
   curl https://api.tmi.example.com/oauth2/providers
   ```

2. **Start the OAuth flow** (open in a browser)

   ```text
   https://accounts.google.com/o/oauth2/auth?
     client_id=YOUR_CLIENT_ID&
     redirect_uri=https://tmi.example.com/oauth2/callback&
     response_type=code&
     scope=openid%20profile%20email&
     state=random-state-value
   ```

3. **Exchange the authorization code** (from the web app)

   ```bash
   curl -X POST https://api.tmi.example.com/oauth2/token?idp=google \
     -H "Content-Type: application/json" \
     -d '{
       "code": "authorization-code-from-callback",
       "state": "random-state-value",
       "redirect_uri": "https://tmi.example.com/oauth2/callback"
     }'
   ```

4. **Verify the token**

   ```bash
   curl https://api.tmi.example.com/oauth2/me \
     -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
   ```

For more details on the API endpoints used above, see [[REST-API-Reference]].

### Automated Testing

You can create a test script (`test-auth.sh`) to validate all providers at once:

```bash
#!/bin/bash

API_URL="https://api.tmi.example.com"

echo "Testing OAuth providers..."
PROVIDERS=$(curl -s ${API_URL}/oauth2/providers)
echo $PROVIDERS | jq .

# Check each provider
for PROVIDER in google github microsoft; do
  echo "Checking $PROVIDER..."
  echo $PROVIDERS | jq ".providers[] | select(.id==\"$PROVIDER\")"
done

echo "Testing JWT endpoint..."
curl -s ${API_URL}/version | jq .
```

## Troubleshooting

For additional troubleshooting guidance, see [[Common-Issues]] and [[Debugging-Guide]].

### Common Issues

#### 1. "Provider not found" Error

**Problem**: The TMI server cannot find the OAuth provider configuration.

**Solutions**:

- Verify that the provider is enabled in your configuration file.
- Check that the required environment variables are set.
- Restart the TMI server after making configuration changes.
- Check the server logs for configuration loading errors.

#### 2. "Invalid redirect URI" Error

**Problem**: The OAuth provider rejects the redirect URI.

**Solutions**:

- Verify the redirect URI in the OAuth provider dashboard matches the configured URI exactly.
- Check for trailing slash differences (`/callback` vs. `/callback/`).
- Ensure the protocol matches (`http` vs. `https`).
- Confirm the domain matches exactly, including `www` if present.

#### 3. "Failed to exchange code" Error

**Problem**: The TMI server cannot exchange the authorization code for tokens.

**Solutions**:

- Verify the client secret is correct.
- Check the callback URL configuration.
- Ensure the authorization code has not expired (use it immediately after receiving it).
- Verify the OAuth provider credentials are still active.

#### 4. Microsoft "userAudience configuration" Error

**Problem**: Endpoint type doesn't match Azure AD app configuration.

**Solution**: Match the endpoint to your app's "Supported account types" setting:

- Personal only → `/consumers/`
- Work/school only → `/organizations/`
- Both → `/common/`
- Specific tenant → `/{tenant-id}/`

#### 5. "CSRF validation failed" Error

**Problem**: State parameter doesn't match.

**Solutions**:

- Verify the web app properly stores and retrieves the state parameter.
- Check for session storage issues.
- Ensure the state value is generated randomly and securely.
- Verify there are no URL encoding issues with the state parameter.

### Debug Mode

Enable detailed OAuth logging:

```yaml
logging:
  level: "debug"
  log_api_requests: true
  log_api_responses: true
```

Check logs for:

```bash
# TMI server logs
journalctl -u tmi -f | grep -i oauth

# Look for:
# - Provider configuration loading
# - OAuth token exchange requests
# - User info API calls
# - JWT token generation
```

### Testing Individual Providers

**Google**:

```bash
# Test Google userinfo endpoint manually
curl https://www.googleapis.com/oauth2/v3/userinfo \
  -H "Authorization: Bearer GOOGLE_ACCESS_TOKEN"
```

**GitHub**:

```bash
# Test GitHub user endpoint
curl https://api.github.com/user \
  -H "Authorization: token GITHUB_ACCESS_TOKEN"

# Test GitHub emails endpoint
curl https://api.github.com/user/emails \
  -H "Authorization: token GITHUB_ACCESS_TOKEN"
```

**Microsoft**:

```bash
# Test Microsoft Graph endpoint
curl https://graph.microsoft.com/v1.0/me \
  -H "Authorization: Bearer MICROSOFT_ACCESS_TOKEN"
```

## SAML Enterprise SSO

<!-- Migrated from: docs/developer/features/saml-implementation-plan.md on 2025-01-24 -->

TMI supports SAML 2.0 authentication for enterprise Single Sign-On (SSO) with identity providers like Okta, Azure AD, and others.

### Overview

SAML 2.0 support enables:

- **Enterprise SSO**: Integration with corporate identity providers
- **Group-Based Authorization**: Access control based on IdP group memberships
- **Provider Isolation**: Groups scoped to specific IdPs prevent cross-provider access
- **Session-Based Group Caching**: Groups cached in Redis for session duration

### SAML Dependencies

TMI uses the [crewjam/saml](https://github.com/crewjam/saml) library (v0.5.1) for SAML 2.0 protocol handling.

### SAML Provider Configuration

Configure SAML providers in your configuration file:

```yaml
oauth:
  providers:
    saml_okta:
      id: "saml_okta"
      name: "Okta SSO"
      type: "saml"
      icon: "fa-solid fa-key"
      enabled: true
      saml:
        entity_id: "https://tmi.example.com"
        acs_url: "https://tmi.example.com/saml/acs"
        slo_url: "https://tmi.example.com/saml/slo"
        idp_metadata_url: "https://okta.example.com/app/metadata"
        sp_private_key_path: "/path/to/sp.key"
        sp_certificate_path: "/path/to/sp.crt"
        attribute_mapping:
          email: "http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress"
          name: "http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name"
          groups: "http://schemas.microsoft.com/ws/2008/06/identity/claims/groups"
```

### SAML Configuration Options

| Option | Description |
| ------ | ----------- |
| `entity_id` | Service Provider entity ID (unique identifier) |
| `acs_url` | Assertion Consumer Service URL (receives SAML responses) |
| `slo_url` | Single Logout URL (optional) |
| `idp_metadata_url` | URL to fetch IdP metadata XML |
| `idp_metadata_xml` | Alternative: static IdP metadata XML |
| `sp_private_key_path` | Path to SP private key file |
| `sp_certificate_path` | Path to SP certificate file |
| `allow_idp_initiated` | Allow IdP-initiated SSO (default: false) |
| `force_authn` | Force reauthentication (default: false) |
| `attribute_mapping` | Map SAML attributes to user fields |
| `group_attribute_name` | SAML attribute containing group memberships |
| `group_prefix` | Optional prefix filter for groups |

### Default Attribute Mappings

TMI provides default attribute mappings for common IdPs:

**Standard Claims (Microsoft/Azure AD)**:

- Email: `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress`
- Name: `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name`
- Groups: `http://schemas.microsoft.com/ws/2008/06/identity/claims/groups`

**Okta-Specific**:

- Email: `email`
- Name: `name`
- Groups: `memberOf`

### SAML Endpoints

TMI exposes these SAML endpoints:

| Endpoint | Description |
| -------- | ----------- |
| `/saml/{provider}/metadata` | SP metadata for IdP configuration |
| `/saml/{provider}/login` | Initiate SAML authentication |
| `/saml/acs` | Assertion Consumer Service (receives SAML responses) |
| `/saml/slo` | Single Logout endpoint |

### Group-Based Access Control

SAML groups enable fine-grained access control:

```json
{
  "authorization": [
    {
      "subject": "security-team",
      "subject_type": "group",
      "idp": "saml_okta",
      "role": "writer"
    }
  ]
}
```

**Provider Isolation**: Groups from different IdPs are treated separately. A "security-team" group from Okta is distinct from "security-team" from Azure AD.

### Group Discovery API

Use the groups endpoint for UI autocomplete:

```bash
GET /oauth2/providers/saml_okta/groups
```

Response:

```json
{
  "idp": "saml_okta",
  "groups": [
    {
      "name": "security-team",
      "display_name": "Security Team",
      "used_in_authorizations": true
    }
  ]
}
```

### Security Considerations

1. **Signature Validation**: All SAML responses are cryptographically validated
2. **Certificate Management**: Regularly rotate SP certificates
3. **Group Caching**: Groups cached in Redis, cleared on logout
4. **Provider Isolation**: Cross-provider access prevented by design

### SAML Resources

- [SAML 2.0 Specification](https://docs.oasis-open.org/security/saml/v2.0/)
- [crewjam/saml Library](https://github.com/crewjam/saml)

## Security Best Practices

1. **HTTPS Only**: Always use HTTPS for OAuth callbacks in production
2. **Secure Secrets**: Never commit client secrets to git
3. **State Parameter**: Always validate state for CSRF protection
4. **Token Storage**: Store tokens securely (httpOnly cookies preferred)
5. **Token Expiration**: Use short expiration for access tokens (1 hour)
6. **Refresh Tokens**: Implement refresh token rotation
7. **Scope Minimization**: Request only necessary OAuth scopes
8. **Regular Rotation**: Rotate OAuth client secrets periodically
9. **Monitor Access**: Log authentication events
10. **Revocation**: Implement token revocation for logout

## Environment Variable-Only Configuration

<!-- Migrated from: docs/operator/oauth-environment-configuration.md on 2025-01-24 -->

TMI supports dynamic OAuth provider discovery through environment variables alone, without requiring YAML configuration files. This approach is ideal for containerized deployments, Heroku, and other platforms where configuration files are less practical.

### Overview

OAuth providers are discovered by scanning for environment variables matching the pattern:

```text
OAUTH_PROVIDERS_<PROVIDER_ID>_ENABLED=true
```

**No hardcoded defaults** -- all configuration must be explicitly provided via environment variables.

### Environment Variable Naming Convention

All OAuth provider configuration uses the pattern:

```text
OAUTH_PROVIDERS_<PROVIDER_ID>_<FIELD>=<value>
```

Where:

- `<PROVIDER_ID>` is an uppercase identifier (e.g., `GOOGLE`, `GITHUB`, `MICROSOFT`)
- Provider keys are automatically converted to lowercase (e.g., `GOOGLE` to `google`)
- Underscores in provider IDs are converted to hyphens (e.g., `MY_PROVIDER` to `my-provider`)

### Required Fields

Each OAuth provider must have these fields configured:

| Variable Pattern | Description | Example |
| --------------- | ----------- | ------- |
| `_ENABLED` | Must be `true` to activate provider | `true` |
| `_CLIENT_ID` | OAuth client ID from provider | `abc123.apps.googleusercontent.com` |
| `_CLIENT_SECRET` | OAuth client secret from provider | `GOCSPX-xyz789...` |
| `_AUTHORIZATION_URL` | Provider's authorization endpoint | `https://accounts.google.com/o/oauth2/auth` |
| `_TOKEN_URL` | Provider's token endpoint | `https://oauth2.googleapis.com/token` |
| `_USERINFO_URL` | Primary userinfo endpoint | `https://www.googleapis.com/oauth2/v3/userinfo` |
| `_SCOPES` | Comma-separated list of scopes | `openid,profile,email` |

### Optional Fields

| Variable Pattern | Description | Example |
| --------------- | ----------- | ------- |
| `_ID` | Provider ID (defaults to lowercase provider key) | `google` |
| `_NAME` | Display name | `Google` |
| `_ICON` | Icon URL or identifier | `https://example.com/google-icon.png` |
| `_ISSUER` | OIDC issuer URL for ID token validation | `https://accounts.google.com` |
| `_JWKS_URL` | JWKS endpoint for ID token verification | `https://www.googleapis.com/oauth2/v3/certs` |
| `_AUTH_HEADER_FORMAT` | Authorization header format (default: `Bearer %s`) | `token %s` |
| `_ACCEPT_HEADER` | Accept header for requests (default: `application/json`) | `application/json` |

### Multiple Userinfo Endpoints

Some providers (like GitHub) require multiple userinfo endpoints:

| Variable Pattern | Description |
| --------------- | ----------- |
| `_USERINFO_URL` | Primary endpoint |
| `_USERINFO_SECONDARY_URL` | Second endpoint (optional) |
| `_USERINFO_ADDITIONAL_URL` | Third endpoint (optional) |

### Claim Mappings

Customize claim extraction using these patterns:

```text
OAUTH_PROVIDERS_<PROVIDER_ID>_USERINFO_CLAIMS_<CLAIM_NAME>=<json_path>
OAUTH_PROVIDERS_<PROVIDER_ID>_USERINFO_SECONDARY_CLAIMS_<CLAIM_NAME>=<json_path>
OAUTH_PROVIDERS_<PROVIDER_ID>_USERINFO_ADDITIONAL_CLAIMS_<CLAIM_NAME>=<json_path>
```

> **Important: Non-OIDC providers MUST set `SUBJECT_CLAIM` explicitly.**
>
> If a provider's userinfo response is not OIDC-compliant (i.e., it does not contain a `sub` field), the default claim mapping for the user's unique identifier will silently fail to extract a value. **TMI now refuses to start at all** if an enabled provider is misconfigured this way (see "Startup Validation" below). The complete examples below for GitHub and Microsoft show the full required mappings.

### Startup Validation

As of TMI v1.4.0, every enabled OAuth provider is classified at startup based on whether its `<issuer>/.well-known/openid-configuration` discovery doc is reachable AND its configured userinfo URL matches the discovery doc's `userinfo_endpoint`:

| Classification | Trigger | Requirement |
|----------------|---------|-------------|
| **OIDCCompliant** | Discovery succeeds AND userinfo URL matches | None — default `sub` mapping is safe |
| **OIDCCustomUserinfo** | Discovery succeeds but userinfo URL differs (e.g., Microsoft Graph `/me` instead of OIDC `/userinfo`) | Explicit `SUBJECT_CLAIM` required |
| **NonOIDC** | No issuer configured, or discovery fails | Explicit `SUBJECT_CLAIM` required |

If any enabled provider fails this check, the server **refuses to start** and logs a precise error naming the env var to set, e.g.:

```text
ERROR [AUTH_CONFIG_ADAPTER] OAuth provider validation failed:
  OAuth provider "github" is classified as NonOIDC; an explicit subject_claim
  mapping is required. Set OAUTH_PROVIDERS_GITHUB_USERINFO_CLAIMS_SUBJECT_CLAIM
  (or claims.subject_claim in YAML) to the field name returned by the provider's
  primary userinfo endpoint (for example: "id" for GitHub or Microsoft Graph,
  "sub" for an OIDC-shaped endpoint).
ERROR oauth provider validation failed: 1 provider(s) misconfigured
```

The discovery probe has a 5-second per-request timeout and a 30-second overall startup budget, with results cached in memory for 24 hours per process. URL comparison is canonicalized (lowercase scheme/host, default ports stripped, trailing slashes normalized) so trivial variations don't cause spurious mismatches.

The built-in `tmi` provider (used for local testing) is exempt because it resolves identity internally and has no external userinfo endpoint.

### Runtime Backstop

If claim extraction ever yields an empty subject at runtime despite startup validation (e.g., hot-deployed config changes without a restart, or a transient anomaly in a provider's response for a single user), TMI now responds **HTTP 502 Bad Gateway** (not 500) with a non-leaky generic message; the operator gets full diagnostics in the server log:

```text
ERROR Runtime backstop triggered: claim extraction produced empty user_id
  (provider_id=github, user_email=alice@example.com,
  subject_claim_path_default=sub). Likely cause: missing
  OAUTH_PROVIDERS_GITHUB_USERINFO_CLAIMS_SUBJECT_CLAIM mapping. See issue #288.
```

#### Standard Claim Names

- `SUBJECT_CLAIM` - User's unique identifier
- `EMAIL_CLAIM` - User's email address
- `EMAIL_VERIFIED_CLAIM` - Email verification status
- `NAME_CLAIM` - Full name
- `GIVEN_NAME_CLAIM` - First name
- `FAMILY_NAME_CLAIM` - Last name
- `PICTURE_CLAIM` - Avatar/profile picture URL
- `GROUPS_CLAIM` - Group memberships

#### Example: GitHub Custom Claims

```bash
OAUTH_PROVIDERS_GITHUB_USERINFO_CLAIMS_SUBJECT_CLAIM=id
OAUTH_PROVIDERS_GITHUB_USERINFO_CLAIMS_NAME_CLAIM=name
OAUTH_PROVIDERS_GITHUB_USERINFO_CLAIMS_PICTURE_CLAIM=avatar_url
OAUTH_PROVIDERS_GITHUB_USERINFO_SECONDARY_CLAIMS_EMAIL_CLAIM=[0].email
OAUTH_PROVIDERS_GITHUB_USERINFO_SECONDARY_CLAIMS_EMAIL_VERIFIED_CLAIM=[0].verified
```

### Additional OAuth Parameters

Add custom parameters to authorization requests:

```text
OAUTH_PROVIDERS_<PROVIDER_ID>_ADDITIONAL_PARAMS_<PARAM_NAME>=<value>
```

#### Example: Google Offline Access

```bash
OAUTH_PROVIDERS_GOOGLE_ADDITIONAL_PARAMS_ACCESS_TYPE=offline
OAUTH_PROVIDERS_GOOGLE_ADDITIONAL_PARAMS_PROMPT=consent
```

### Complete Environment Variable Examples

#### Google OAuth (Environment Variables Only)

```bash
OAUTH_PROVIDERS_GOOGLE_ENABLED=true
OAUTH_PROVIDERS_GOOGLE_CLIENT_ID=123456789.apps.googleusercontent.com
OAUTH_PROVIDERS_GOOGLE_CLIENT_SECRET=GOCSPX-abc123def456
OAUTH_PROVIDERS_GOOGLE_NAME=Google
OAUTH_PROVIDERS_GOOGLE_ICON=https://example.com/google.png
OAUTH_PROVIDERS_GOOGLE_AUTHORIZATION_URL=https://accounts.google.com/o/oauth2/auth
OAUTH_PROVIDERS_GOOGLE_TOKEN_URL=https://oauth2.googleapis.com/token
OAUTH_PROVIDERS_GOOGLE_USERINFO_URL=https://www.googleapis.com/oauth2/v3/userinfo
OAUTH_PROVIDERS_GOOGLE_ISSUER=https://accounts.google.com
OAUTH_PROVIDERS_GOOGLE_JWKS_URL=https://www.googleapis.com/oauth2/v3/certs
OAUTH_PROVIDERS_GOOGLE_SCOPES=openid,profile,email
```

#### GitHub OAuth (Environment Variables Only)

```bash
OAUTH_PROVIDERS_GITHUB_ENABLED=true
OAUTH_PROVIDERS_GITHUB_CLIENT_ID=Iv1.abc123def456
OAUTH_PROVIDERS_GITHUB_CLIENT_SECRET=ghp_xyz789abc123
OAUTH_PROVIDERS_GITHUB_NAME=GitHub
OAUTH_PROVIDERS_GITHUB_ICON=https://example.com/github.png
OAUTH_PROVIDERS_GITHUB_AUTHORIZATION_URL=https://github.com/login/oauth/authorize
OAUTH_PROVIDERS_GITHUB_TOKEN_URL=https://github.com/login/oauth/access_token
OAUTH_PROVIDERS_GITHUB_USERINFO_URL=https://api.github.com/user
OAUTH_PROVIDERS_GITHUB_USERINFO_SECONDARY_URL=https://api.github.com/user/emails
OAUTH_PROVIDERS_GITHUB_AUTH_HEADER_FORMAT=token %s
OAUTH_PROVIDERS_GITHUB_ACCEPT_HEADER=application/json
OAUTH_PROVIDERS_GITHUB_SCOPES=user:email
OAUTH_PROVIDERS_GITHUB_USERINFO_CLAIMS_SUBJECT_CLAIM=id
OAUTH_PROVIDERS_GITHUB_USERINFO_CLAIMS_NAME_CLAIM=name
OAUTH_PROVIDERS_GITHUB_USERINFO_CLAIMS_PICTURE_CLAIM=avatar_url
OAUTH_PROVIDERS_GITHUB_USERINFO_SECONDARY_CLAIMS_EMAIL_CLAIM=[0].email
OAUTH_PROVIDERS_GITHUB_USERINFO_SECONDARY_CLAIMS_EMAIL_VERIFIED_CLAIM=[0].verified
```

#### Microsoft OAuth (Environment Variables Only)

```bash
OAUTH_PROVIDERS_MICROSOFT_ENABLED=true
OAUTH_PROVIDERS_MICROSOFT_CLIENT_ID=12345678-1234-1234-1234-123456789abc
OAUTH_PROVIDERS_MICROSOFT_CLIENT_SECRET=abc~123DEF456ghi789
OAUTH_PROVIDERS_MICROSOFT_NAME=Microsoft
OAUTH_PROVIDERS_MICROSOFT_ICON=https://example.com/microsoft.png
# Use UUID-based URLs for personal Microsoft accounts
OAUTH_PROVIDERS_MICROSOFT_AUTHORIZATION_URL=https://login.microsoftonline.com/9188040d-6c67-4c5b-b112-36a304b66dad/oauth2/v2.0/authorize
OAUTH_PROVIDERS_MICROSOFT_TOKEN_URL=https://login.microsoftonline.com/9188040d-6c67-4c5b-b112-36a304b66dad/oauth2/v2.0/token
OAUTH_PROVIDERS_MICROSOFT_USERINFO_URL=https://graph.microsoft.com/v1.0/me
OAUTH_PROVIDERS_MICROSOFT_ISSUER=https://login.microsoftonline.com/9188040d-6c67-4c5b-b112-36a304b66dad/v2.0
OAUTH_PROVIDERS_MICROSOFT_JWKS_URL=https://login.microsoftonline.com/9188040d-6c67-4c5b-b112-36a304b66dad/discovery/v2.0/keys
OAUTH_PROVIDERS_MICROSOFT_SCOPES=openid,profile,email,User.Read
OAUTH_PROVIDERS_MICROSOFT_USERINFO_CLAIMS_SUBJECT_CLAIM=id
OAUTH_PROVIDERS_MICROSOFT_USERINFO_CLAIMS_EMAIL_CLAIM=mail
OAUTH_PROVIDERS_MICROSOFT_USERINFO_CLAIMS_NAME_CLAIM=displayName
OAUTH_PROVIDERS_MICROSOFT_USERINFO_CLAIMS_GIVEN_NAME_CLAIM=givenName
OAUTH_PROVIDERS_MICROSOFT_USERINFO_CLAIMS_FAMILY_NAME_CLAIM=surname
OAUTH_PROVIDERS_MICROSOFT_USERINFO_CLAIMS_EMAIL_VERIFIED_CLAIM=true
```

**Important Notes for Microsoft**:

1. **UUID vs /consumers**: Microsoft returns the UUID-based issuer (`9188040d-6c67-4c5b-b112-36a304b66dad`) for personal accounts instead of `/consumers`. You MUST use the UUID in all URLs for issuer validation to pass.

2. **Finding your tenant UUID**: The UUID `9188040d-6c67-4c5b-b112-36a304b66dad` is the standard Microsoft consumer tenant. For organizational tenants, use your organization's tenant ID.

3. **Issuer URL matching**: The `ISSUER` URL must exactly match what Microsoft returns in ID tokens, or OIDC validation will fail.

### Heroku Configuration

To configure providers in Heroku:

```bash
# Set variables one at a time
heroku config:set OAUTH_PROVIDERS_GOOGLE_ENABLED=true --app your-app-name
heroku config:set OAUTH_PROVIDERS_GOOGLE_CLIENT_ID=your-client-id --app your-app-name
# ... etc

# Or use Heroku dashboard UI to set all variables
```

### Verifying Configuration

Check loaded providers in application logs:

```text
OAuth providers loaded providers_count=3 enabled_providers=[google github microsoft]
```

Each provider should log:

```text
Loaded OAuth provider configuration provider_key=google name=Google
```

### Environment Variable Troubleshooting

#### Provider not appearing

- Verify `OAUTH_PROVIDERS_<PROVIDER_ID>_ENABLED=true` is set
- Check provider ID format (must be uppercase in environment variable)
- Review application logs for discovery output

#### OIDC issuer mismatch error

```text
failed to create OIDC provider: oidc: issuer URL provided to client (...) did not match the issuer URL returned by provider (...)
```

**Solution**: Set `OAUTH_PROVIDERS_<PROVIDER_ID>_ISSUER` to the exact URL the provider returns. For Microsoft personal accounts, use the UUID-based URL (`9188040d-6c67-4c5b-b112-36a304b66dad`), not `/consumers`.

#### Missing userinfo data

- Verify `USERINFO_URL` is correct
- Check claim mappings match provider's JSON response
- Add secondary/additional endpoints if needed

## Managing Multiple Environments

### Environment-Specific OAuth Apps

Create separate OAuth applications for each environment:

| Environment | Google App | GitHub App | Microsoft App |
| ----------- | --------- | ---------- | ------------- |
| Development | TMI Dev | tmi-dev | TMI Development |
| Staging | TMI Staging | tmi-staging | TMI Staging |
| Production | TMI Production | tmi-prod | TMI Production |

Benefits:

- Separate credentials per environment
- Different redirect URIs
- Independent monitoring
- Safer testing

### Configuration Management

Use environment-specific configurations:

```bash
# Development
export CONFIG_ENV=development
./tmiserver --config=config-${CONFIG_ENV}.yml

# Production
export CONFIG_ENV=production
./tmiserver --config=config-${CONFIG_ENV}.yml
```

## Next Steps

- [Component Integration](Component-Integration) - Connect web app to authentication
- [Database Setup](Database-Setup) - Configure user storage
- [Post-Deployment](Post-Deployment) - Test authentication flow
- [Security Best Practices](Security-Best-Practices) - Additional security hardening

## Related Pages

- [Deploying TMI Server](Deploying-TMI-Server)
- [Deploying TMI Web Application](Deploying-TMI-Web-Application)
- [Configuration Reference](Configuration-Reference)
- [Security Best Practices](Security-Best-Practices)
- [Troubleshooting Common Issues](Common-Issues)
