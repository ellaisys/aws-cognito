# AGENTS.md

## Purpose and scope

This guide is for developers and AI agents implementing `ellaisys/aws-cognito` in a **consuming Laravel application**.

It explains how to assess the application's requirements, select the package capabilities that fit, and implement a maintainable integration. It is not a guide to developing, maintaining, testing, releasing, or contributing to the package itself.

The package supports both straightforward integrations using its preconfigured Laravel integration and advanced integrations in which an application takes ownership of some or all routes, controllers, views, or workflows. Choose the approach that fits the actual requirements; do not assume that one approach is appropriate for every application.

## Operating principles

1. **Understand before changing.** Inspect the consuming application's Laravel and PHP versions, authentication configuration, user model, database schema, routes, middleware, frontend, and existing authentication flows before proposing changes.
2. **Integrate first. Customize where appropriate. Extend only when necessary.** Start with existing package capabilities and supported configuration. Use customization and extension points when the requirements call for them.
3. **Respect the package/application boundary.** Use the package for its reusable AWS Cognito and Laravel authentication capabilities. Keep application-specific business rules, authorization, user data, workflows, and presentation in the consuming application where appropriate. Some requirements legitimately span both layers; assess them against the actual requirement and available package capabilities.
4. **Prefer the least invasive solution.** Do not replace working package functionality or introduce duplicate implementations without a clear reason.
5. **Verify behaviour, not assumptions.** When documentation is unclear, appears outdated, or conflicts with another document or the installed package version, inspect the relevant package configuration and source and verify behaviour in the consuming application's actual dependency version. State unresolved uncertainty rather than inventing behaviour.
6. **Do not modify package source merely to solve an application-specific requirement.** If a reusable package capability genuinely needs to change and existing configuration, customization, or extension points are insufficient, explain why and identify the smallest appropriate package-level change. Do not silently edit the dependency as a shortcut.

## 1. Understand the consuming application

Before implementation, establish:

- The installed PHP and Laravel versions and the exact installed `ellaisys/aws-cognito` version.
- The application's current authentication guards, providers, middleware, session configuration, and any existing authentication package or framework starter kit.
- The user model, its authentication implementation, database table, primary key, and existing identity-related columns.
- Whether the application needs browser/session authentication, token-based API authentication, or both.
- Whether the client is Blade/server-rendered, SPA, mobile, API-only, or a combination.
- Existing route names, URL prefixes, middleware, frontend conventions, and error/validation response expectations.
- Which user attributes are managed by Cognito and which are owned by the application.

Do not assume that an application is a greenfield Laravel installation. Preserve existing application conventions unless there is a concrete reason to change them.

## 2. Installation and package configuration

Use the package's installation and configuration documentation for the installed release:

- [README_CONFIG.md](docs/README_CONFIG.md) — Laravel/AWS setup, environment configuration, migrations, user model, and related setup.
- [COGNITOCONFIG.md](docs/COGNITOCONFIG.md) — AWS IAM and Cognito configuration.
- [README_CONSOLE.md](docs/README_CONSOLE.md) — package console/setup commands.

Check the installed package's Composer constraints and the application's actual framework version. Do not rely on a compatibility statement from a different release or assume that a Composer constraint alone proves full functional compatibility. If repository documentation and package metadata disagree, identify the discrepancy and verify the exact version being installed.

Protect AWS credentials and application secrets. Do not put credentials, tokens, client secrets, or private keys in source control, logs, screenshots, or generated examples. Use the consuming application's environment and secret-management practices.

## 3. Laravel authentication and local identity

Review the application's existing `config/auth.php`, user provider, guard definitions, and user model before changing them.

The package provides Laravel integration including the `cognito-session` and `cognito-token` guards. Select and configure the guard that matches the application's session or token authentication requirements; do not replace Laravel's authentication configuration wholesale without checking its existing purpose.

Pay particular attention to local identity mapping:

- Cognito's `sub` is an external Cognito subject identifier. It is not automatically the consuming application's primary key.
- The consuming application should continue to use its own local user identifier as its application identity.
- The package's configured subject mapping (including `user_subject_uuid` in the package configuration) connects the Cognito identity to the local user.
- Inspect the actual user model and schema before adding columns or changing the mapping. Package migrations may already provide required fields; avoid duplicate migrations or columns.
- If using a custom user model, follow the package documentation for the required authentication trait or manually implemented subject identifier support. Do not assume the default model setup applies unchanged.

See [README_CONFIG.md](docs/README_CONFIG.md) and [README_CORE.md](docs/README_CORE.md) for the documented model and core integration details.

### Attribute mapping and synchronization

Treat Cognito attributes and application-owned user fields as distinct sources of data. Inspect the installed package's configuration and implementation to establish exactly which attributes are mapped and when synchronization occurs.

Only synchronize attributes that the application explicitly intends to manage through Cognito. Do not allow ordinary Cognito attribute synchronization to overwrite application-owned profile, authorization, or business data. Treat package-managed identity mapping fields (such as the local Cognito subject mapping) separately from ordinary profile attributes.

Do not assume a synchronization timing or default policy that has not been verified for the installed package version. Make the ownership and update policy explicit in the consuming application.

## 4. Choose the routes, controllers, and views integration model

The package provides preconfigured web and API routes, controllers, views, and Blade components to accelerate common integrations. These are defaults that can be used, customized, or selectively ignored. They are not mandatory for every application.

Read [README_ROUTES.md](docs/README_ROUTES.md) before changing route, controller, or view behaviour.

Choose deliberately from the following approaches:

### Use the preconfigured integration

When the package's routes, controllers, response formats, and views meet the requirements, use them. Check the configured web/API prefixes and the routes actually registered by the installed version.

### Customize package controllers or views

Where the package integration is suitable but needs application-specific changes, use the documented publishing/customization mechanisms. For example, the routes guide documents publishing controllers with the `controllers` tag and views with the `views` tag. Follow the package's documented layout configuration when using an application-owned Blade layout.

Do not publish files simply because they are available. Publishing creates application-owned copies that the application must maintain; do it when the required customization justifies that ownership.

### Ignore package routes and/or views

For advanced integrations that need application-owned endpoints or presentation, the package provides independent opt-out methods:

```php
use Ellaisys\\Cognito\\AwsCognito;

public function register(): void
{
    AwsCognito::ignoreRoutes();
    AwsCognito::ignoreViews();
}
```

Typically, these calls belong in the `register()` method of the consuming application's `AppServiceProvider`, as documented in [README_ROUTES.md](docs/README_ROUTES.md).

Use each method independently according to the intended ownership:

- `ignoreRoutes()` prevents the package's preconfigured routes/controllers from being registered.
- `ignoreViews()` prevents the package-provided views from being registered.

Ignoring routes does not imply that views are ignored, and ignoring views does not imply that routes are ignored. Do not call both automatically. After opting out, implement and register the application-owned routes, controllers, and/or views that the chosen integration requires.

Custom routes and controllers are valid advanced integration choices. They should still reuse the package's documented services and authentication capabilities where those meet the requirement, rather than reimplementing Cognito protocol behaviour unnecessarily.

## 5. Implement authentication workflows

Identify the workflows the application actually needs. Do not enable or build every feature merely because the package supports it.

Use the relevant documentation as the starting point:

- [README_CORE.md](docs/README_CORE.md) — core registration, authentication, password, token, and account workflows.
- [README_SRP.md](docs/README_SRP.md) — Secure Remote Password (SRP) authentication.
- [README_MFA.md](docs/README_MFA.md) — multi-factor authentication.
- [README_FIDO2.md](docs/README_FIDO2.md) — passkeys and WebAuthn/FIDO2.
- [README_DEVICE_AUTH.md](docs/README_DEVICE_AUTH.md) — remembered devices and device authentication.
- [README_ROUTES.md](docs/README_ROUTES.md) — the package's preconfigured web and API endpoints.

For each workflow, verify the required Cognito User Pool and app-client settings, package configuration, guard/session context, frontend requirements, and expected challenge/response sequence. Do not infer support for a workflow from a route name alone.

When implementing custom controllers or frontend flows, preserve the package's expected authentication lifecycle and response contracts. Avoid duplicating SRP, token validation, challenge handling, or other protocol-level behaviour if the package already exposes a suitable capability.

## 6. Keep application responsibilities in the right place

The consuming application remains responsible for its business domain. This commonly includes:

- Authorization policies, roles, permissions, and access decisions.
- Application-specific profile and business data.
- Tenant membership and application-specific account lifecycle rules.
- Application workflows triggered by registration, login, verification, MFA, or account changes.
- Presentation, navigation, user experience, and application-specific validation.
- Application-specific logging, auditing, and operational integration.

These are guidelines, not an absolute separation. For example, registration lifecycle, identity mapping, attribute synchronization, MFA policy, and authentication orchestration may involve both Cognito and the application. Inspect the package's existing behaviour and extension points, then decide where each responsibility belongs.

Do not treat successful Cognito authentication as proof that a user is authorized to perform an application action. Apply the consuming application's authorization rules independently.

## 7. Security and operational considerations

- Keep AWS credentials and Cognito app-client secrets out of source control and client-side code.
- Use secure transport and the consuming application's appropriate production session and cookie settings.
- Protect access and refresh tokens; do not expose them in URLs, browser-visible diagnostics, or logs.
- Apply authorization checks to protected application routes and actions, including custom routes.
- Handle authentication challenges, MFA, passkeys, token expiry, and failures without leaking secrets or unnecessary account information.
- Validate custom request handling and maintain consistent, intentional API response formats.
- Review the Cognito User Pool and app-client settings alongside Laravel configuration; a correct setting in one layer does not compensate for an incompatible setting in the other.

## 8. Verify the integration in the consuming application

After implementation, verify the actual application behaviour, including the parts affected by the change:

- Confirm the intended guards and user provider are active.
- Confirm route registration and middleware using the application's route-listing tools.
- Confirm local user resolution maps the correct Cognito subject to the intended local user.
- Exercise the required registration, verification, sign-in, challenge, logout, password, refresh, MFA, passkey, or device workflows as applicable.
- Check validation and error handling for both browser and API clients.
- Confirm custom routes do not unintentionally collide with package routes or other application routes.
- Confirm package routes/views that were intentionally ignored are not being registered or used.
- Confirm application-owned fields are not overwritten by Cognito attribute synchronization.
- Verify security-sensitive behaviour in the deployed configuration, not only in local development.

If behaviour differs from the documentation, inspect the installed package version and relevant implementation before changing application code. Record the version and the observed behaviour when reporting a discrepancy.

## 9. Documentation and uncertainty

Use the linked package documentation as a guide, but do not treat every page as necessarily current for every release. When a detail matters to an implementation:

1. Check the documentation relevant to that feature.
2. Check the installed package's configuration and source for the exact version in use.
3. Check the consuming application's existing configuration and implementation.
4. Verify the behaviour in the application where practical.

Do not invent configuration keys, method names, route names, defaults, or lifecycle semantics. In particular, do not present an unverified behaviour as a package contract merely because it seems conventional for Laravel or Cognito.

If repository documentation, Composer metadata, and implementation appear inconsistent, call out the discrepancy and base the integration decision on verified behaviour for the installed version.

## Decision summary

- Use package defaults when they meet the requirement.
- Customize package controllers or views when the package integration is otherwise suitable and the documented publishing approach is appropriate.
- Use `ignoreRoutes()` and `ignoreViews()` independently when the application needs to own those integration surfaces.
- Build custom routes, controllers, views, or workflows when the requirements justify them, reusing package capabilities where appropriate.
- Keep application business and authorization responsibilities in the consuming application where appropriate.
- Consider package source changes only when a genuine reusable package requirement cannot be met through existing capabilities or extension points, and explain the reason before proposing the change.
