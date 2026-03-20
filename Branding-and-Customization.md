# Branding and Customization

TMI supports several branding and customization options that allow operators to tailor the application's appearance to their organization. Some options are configured on the TMI server and applied at runtime, while others are set in the web application's environment files at build time.

## Configuration Summary

| Capability | Where Configured | When Applied | Config Key |
|---|---|---|---|
| Navbar and PDF report logo | TMI server | Runtime | `ui.logo_url` |
| Organization name in footer | TMI server | Runtime | `ui.organization_name` |
| Organization URL in footer | TMI server | Runtime | `ui.organization_url` |
| Support link in footer | TMI server | Runtime | `ui.support_url` |
| Data classification label (footer and PDF) | TMI server | Runtime | `ui.data_classification` |
| Confidentiality warning (PDF reports only) | TMI server | Runtime | `ui.confidentiality_warning` |
| Suppress About link in footer | TMI-UX environment | Build time | `suppressAboutLink` |
| Suppress Privacy and ToS links in footer | TMI-UX environment | Build time | `suppressPrivacyTosLinks` |
| Operator name on About page | TMI-UX environment | Build time | `operatorName` |
| Operator contact on About page | TMI-UX environment | Build time | `operatorContact` |
| Operator jurisdiction on About page | TMI-UX environment | Build time | `operatorJurisdiction` |
| Light/dark/colorblind theme | Per-user preference | Runtime | User preferences (synced to server) |

## Server-Side Branding (Runtime)

These options are configured on the TMI server and delivered to the web application via the `GET /config` endpoint. Changes take effect without rebuilding the web application.

### Custom Logo

The `ui.logo_url` field specifies a URL to a custom logo image that replaces the default TMI logo in the navigation bar and in generated PDF reports.

**Requirements:**
- Must serve `image/png` content type
- Maximum file size: 2 MB
- The URL must be accessible from the user's browser

If no custom logo is configured, the default TMI logo is used.

### Organization Identity

The footer can display your organization's name and link:

- **`ui.organization_name`** - Displayed as text in the page footer
- **`ui.organization_url`** - If set, the organization name becomes a hyperlink to this URL

### Support Link

- **`ui.support_url`** - Adds a support link to the page footer that opens in a new tab

### Data Classification and Confidentiality

- **`ui.data_classification`** - Displayed as a label in the page footer and included in generated PDF reports. Use this for classification markings such as "CONFIDENTIAL" or "INTERNAL USE ONLY".
- **`ui.confidentiality_warning`** - Included on the title page of generated PDF reports. Use this for detailed confidentiality notices or handling instructions. This field does not appear in the web application UI.

## Web Application Settings (Build Time)

These options are set in the TMI-UX environment files (e.g., `src/environments/environment.prod.ts`) and require rebuilding the web application to take effect. See [[Configuration-Reference]] for the full list of environment settings.

### Footer Link Visibility

- **`suppressAboutLink`** - Set to `true` to hide the About link in the footer. Default: `false`.
- **`suppressPrivacyTosLinks`** - Set to `true` to hide both the Privacy Policy and Terms of Service links in the footer. Default: `false`. These two links share a single toggle and cannot be hidden independently.

### Operator Information

The About page displays operator information configured in the environment:

- **`operatorName`** - Name of the organization operating this TMI instance. Default: `'TMI Operator'`.
- **`operatorContact`** - Contact information (email, URL, or other). Default: `'contact@example.com'`.
- **`operatorJurisdiction`** - Legal jurisdiction of the operator. Default: `''` (empty).

## Per-User Theme

Users can switch between four theme combinations via their personal preferences:

- Light mode with standard palette
- Light mode with colorblind-accessible palette (Okabe-Ito)
- Dark mode with standard palette
- Dark mode with colorblind-accessible palette (Okabe-Ito)

Theme preferences are stored per-user and synced to the server. This is a user-level setting, not a deployment-level configuration.

## Related Pages

- [[Configuration-Reference]] - Full configuration reference for server and web application
- [[Deploying-TMI-Web-Application]] - Web application deployment and environment setup
- [[Deploying-TMI-Server]] - Server deployment and configuration
