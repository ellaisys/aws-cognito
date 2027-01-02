# AGENTS.md

> [!NOTE]
> Last Updated: <!-- AUTO:last_updated -->2027-01-01<!-- /AUTO:last_updated -->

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

## 2. Vanilla Laravel installation: implementation sequence

The following is a practical starting sequence for a new Laravel application using the package's conventional web integration. It is a baseline, not a requirement to use every package default. Adapt it to the Laravel version and the application's actual needs.

### Step 1 — Check prerequisites and install the package

Confirm that the PHP version and extensions meet the package's Composer requirements. The current repository `composer.json` declares PHP `^8.1` and requires the `gmp` extension; it also declares Illuminate component constraints for Laravel 10 through 13. Check the metadata for the exact package release being installed.

Install the package:

```sh
composer require ellaisys/aws-cognito
```

Laravel package auto-discovery registers the package service provider for supported Laravel versions. Do not manually register the provider unless the Laravel version or installation requires it. The package's documented legacy manual-registration instructions apply to Laravel versions before package auto-discovery.

### Step 2 — Configure AWS Cognito

Create or identify an AWS Cognito User Pool and an App Client for the Laravel application. Configure sign-in attributes, verification, self-registration, authentication flows, callback/sign-out URLs, OAuth scopes, MFA, and passkeys according to the workflows the application intends to use.

The package's [COGNITOCONFIG.md](docs/COGNITOCONFIG.md) describes the AWS setup and the settings expected by its documented flows. Do not enable every authentication flow by default; select only those required by the application.

Configure the AWS identity used by the package with appropriately scoped permissions. Follow least privilege and the organisation's credential-management policy; do not copy broad example IAM permissions into production without reviewing them.

### Step 3 — Configure the Laravel environment

Add the required AWS and Cognito values to the application's `.env` file. The configuration guide documents these names:

```env
AWS_ACCESS_KEY_ID=your-access-key-id
AWS_SECRET_ACCESS_KEY=your-secret-access-key
AWS_DEFAULT_REGION=your-aws-region

AWS_COGNITO_CLIENT_ID=your-app-client-id
AWS_COGNITO_CLIENT_SECRET=your-app-client-secret
AWS_COGNITO_USER_POOL_ID=your-user-pool-id
AWS_COGNITO_REGION=your-cognito-region
AWS_COGNITO_VERSION=latest
```

Some values are optional and have defaults in the package configuration. If the App Client has no client secret, review the documented `AWS_COGNITO_CLIENT_SECRET_ALLOW=false` setting.

Before using or changing an environment key, check the installed release's `config/cognito.php` and documentation. In particular, verify the exact User Pool ID key expected by that release rather than resolving any naming differences by guesswork. Keep secrets out of source control.

### Step 4 — Decide how Cognito resources will be provisioned

There are two valid starting points:

- **Use existing AWS resources.** If the User Pool and App Client have already been provisioned, verify their settings against the workflows and package configuration. Configure the Laravel environment with the corresponding identifiers and credentials. You do not need to run the package installer merely because it exists.
- **Provision or configure resources with the package command.** Review `php artisan cognito:install --help` first, then run the command only if its supported setup actions are appropriate for the target AWS account and environment:

```sh
php artisan cognito:install
```

The command can configure supported User Pool and App Client settings, synchronize configuration values with the application's `.env` file, and may create a default Cognito group. It can modify AWS resources. Understand each prompt and the target account/User Pool before proceeding, especially outside development.

Do not treat manual AWS setup followed by `cognito:install` as a mandatory sequence. Choose one provisioning path, then verify that the resulting AWS resources and Laravel configuration agree.

### Step 5 — Review and run database migrations

Ensure the Laravel database connection is configured. Before running migrations, inspect the package migrations and the application's existing user schema:

```sh
php artisan migrate:status
```

The package service provider registers its migrations. The package documentation describes a Cognito subject column (by default, `sub`) on the local `users` table. Run the application's normal migration command when the required package migrations are pending:

```sh
php artisan migrate
```

The migration and the model trait have related but distinct roles: the migration supplies the local database column/schema used for subject mapping; `CognitoAuthenticatable` supplies package model behaviour, including the documented subject-management integration. Adding the trait does not create the database column, and adding the column alone does not add the trait's behaviour.

If the application intentionally uses `AwsCognito::ignoreMigrations()`, it must provide the required schema itself. If it uses a custom user model or does not use the trait, verify and implement the subject mapping required by the installed package version. Do not add a second subject column or a duplicate migration when the package migration or application schema already provides it. See [README_CONFIG.md](docs/README_CONFIG.md) for the documented migration and subject-column details.

### Step 6 — Configure the User model

For the conventional Laravel user model, the package documentation recommends adding `CognitoAuthenticatable`:

```php
use Ellaisys\Cognito\Concerns\CognitoAuthenticatable;

class User extends Authenticatable
{
    use CognitoAuthenticatable;

    // Keep the application's existing model implementation.
}
```

Adapt the namespace and model declaration to the application. If using a custom user model or omitting the trait, follow the package's documented requirements for implementing the Cognito subject identifier. Configure the package's user model setting when the application uses a non-default model.

Keep the application's local primary key as its application identity. Cognito's `sub` is an external subject identifier used to map the Cognito identity to the local user.

### Step 7 — Configure Laravel authentication

For a conventional browser/session integration, configure the `web` guard to use the package's `cognito-session` driver and the intended user provider. If the application also needs token-based API authentication, configure an API guard with `cognito-token` as appropriate.

The package documentation illustrates:

```php
'guards' => [
    'web' => [
        'driver' => 'cognito-session',
        'provider' => 'users',
    ],
    'api' => [
        'driver' => 'cognito-token',
        'provider' => 'users',
    ],
],
```

Do not blindly replace the application's complete `config/auth.php`. Preserve unrelated guards and providers and configure only the drivers the application needs. Verify the provider's model points to the intended local user model.

### Step 8 — Use the package middleware alias

The package registers the `aws-cognito` middleware alias automatically through its service provider when the default `middleware_aliases` configuration is in use. A conventional installation should not need a second, manual alias registration in `bootstrap/app.php` or `app/Http/Kernel.php`.

Before adding or changing an alias:

- Check the installed release's `config/cognito.php`, especially `middleware_aliases`.
- Check whether the application has published or overridden the package configuration.
- Keep the `aws-cognito` alias when using the package middleware or its preconfigured routes. If your configuration removed it, restore it in `cognito.middleware_aliases` or register it manually under the same name. If you need a different authentication alias, use application-owned middleware and either add its alias to `cognito.middleware_aliases` or register it manually.

Apply the middleware only to routes that require authentication; do not assume every route should be protected by Cognito middleware. See [README_CONFIG.md](docs/README_CONFIG.md) for configuration details.

### Step 9 — Choose the routes, controllers, and views approach

For a vanilla application, start by evaluating the package's preconfigured web routes, controllers, views, and Blade components. Review [README_ROUTES.md](docs/README_ROUTES.md) and inspect the registered routes in the installed version.

If the defaults meet the requirements, use them. If the application needs custom behaviour or presentation, publish and customize the documented controllers or views. If it needs full ownership, independently opt out of package routes and/or views from the consuming application's `AppServiceProvider`:

```php
use Ellaisys\Cognito\AwsCognito;

public function register(): void
{
    AwsCognito::ignoreRoutes(); // Only when replacing package routes.
    AwsCognito::ignoreViews();  // Only when replacing package views.
}
```

These methods are independent. After opting out, provide the application-owned routes/controllers/views required by the chosen integration. Do not call both automatically.

### Step 10 — Configure frontend assets when using package Blade components

If using the package-provided Blade components, follow the Vite instructions in [README_CONFIG.md](docs/README_CONFIG.md). The documented components use Bootstrap-based styling and JavaScript behaviour; ensure the required Bootstrap modal functionality and package assets are available in the application's build.

If the application uses Tailwind or another frontend stack, assess whether the package's default views fit. Customize or replace the views as appropriate rather than assuming the default Bootstrap presentation will match.

Build the frontend assets using the application's normal Vite workflow, for example:

```sh
npm run build
```

### Step 11 — Verify the baseline integration

At minimum, verify:

- Laravel boots and package configuration resolves without errors.
- The intended guards and user provider are active.
- The package migrations have run and local user subject mapping is available.
- The intended Cognito routes are registered, or intentionally ignored and replaced.
- The login page and required frontend assets render if using package views.
- A test user can complete the required sign-in and verification flow.
- The local authenticated user resolves to the correct application user.
- Logout and session/token expiry behave as expected for the installed package version.
- Protected application routes enforce authentication and application authorization separately.

Add further checks for password reset, MFA, passkeys, device authentication, API access, or other features only when the application uses them.

For detailed troubleshooting and feature-specific implementation, continue with the relevant sections below and the package documentation.

## 3. Installation and package configuration

Use the package's installation and configuration documentation for the installed release:

- [README_CONFIG.md](docs/README_CONFIG.md) — Laravel/AWS setup, environment configuration, migrations, user model, and related setup.
- [COGNITOCONFIG.md](docs/COGNITOCONFIG.md) — AWS IAM and Cognito configuration.
- [README_CONSOLE.md](docs/README_CONSOLE.md) — package console/setup commands.

Check the installed package's Composer constraints and the application's actual framework version. Do not rely on a compatibility statement from a different release or assume that a Composer constraint alone proves full functional compatibility. If repository documentation and package metadata disagree, identify the discrepancy and verify the exact version being installed.

Protect AWS credentials and application secrets. Do not put credentials, tokens, client secrets, or private keys in source control, logs, screenshots, or generated examples. Use the consuming application's environment and secret-management practices.

## 4. Laravel authentication and local identity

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

## Cognito identity lifecycle: registration, invitation, and sign-in

The normal package-managed registration and invitation flows establish the local identity mapping. Sign-in then uses that mapping to resolve the local Laravel user and establish the appropriate authenticated context. Keep these as distinct stages when designing or troubleshooting an integration.

### Registration and invitation create the local identity mapping

When the package's standard `RegistersUsers` workflow successfully registers a user with Cognito, it also calls `createUserInDatastore()` to create the corresponding local Laravel user record. The self-registration flow persists the Cognito `UserSub` in the configured local subject field.

The package's invitation flow follows the same overall principle: after successfully inviting/creating the Cognito user, it creates the corresponding local Laravel user record and maps the Cognito `sub` attribute returned by the invitation flow into the configured subject field.

This mapping is performed by the package's standard registration/invitation code when the configured user model exposes the package's `hasSubTrait()` support (normally by using `CognitoAuthenticatable`). Verify the actual configured provider, model, schema, and trait. Do not assume the subject is persisted automatically if the application uses a custom model or has omitted that support.

### Sign-in resolves the local user by the Cognito `sub`

On sign-in, Cognito authenticates the user and the package obtains the authenticated Cognito subject (`sub`). The package uses that subject, through the configured subject field (default: `sub`), to find the corresponding local Laravel user. It is this local user that Laravel authenticates; the Cognito subject is the mapping key, not the Laravel primary key.

The selected guard determines the resulting authenticated context:

- **Web/session authentication:** `CognitoSessionGuard` resolves the local user using the Cognito subject and establishes the Laravel authenticated session.
- **Token/API authentication:** On subsequent API requests, `CognitoTokenGuard` validates the presented Cognito token and requires its claim in the package's token store. It uses the stored claim's `sub` to resolve the local Laravel user. A valid Cognito token without a stored claim is not sufficient.

Do not describe this as registration or user creation happening on every sign-in. In the normal package-managed lifecycle, registration or invitation has already created the local user and stored the subject mapping; sign-in uses that existing mapping.

### Users created outside the package registration/invitation flows

A user created directly in Cognito or through another external process may not have a local Laravel record mapped to their `sub`. During sign-in through either guard, a missing mapping raises `NoLocalUserException` by default. If `cognito.add_missing_local_user` is enabled, the sign-in flow attempts to provision a local user from Cognito attributes using the configured model and attribute mapping. This option does not apply when the token guard authenticates an incoming bearer token: if the subject lookup finds no local user, the guard returns no authenticated user.

### Verify the complete lifecycle

1. Confirm that successful package-managed self-registration creates the Cognito user and the corresponding local Laravel user, with the Cognito `UserSub` stored in the configured subject field.
2. Confirm that successful package-managed invitation creates the Cognito user and the corresponding local Laravel user, with the returned Cognito `sub` stored in that field.
3. Confirm that sign-in obtains the Cognito `sub` and resolves the intended local user using that value.
4. Confirm that the configured guard establishes the appropriate Laravel session or authenticated API/token context for that local user.
5. Test repeat sign-in, unknown or unlinked subjects, externally created Cognito users, conflicting identity mappings, disabled/deleted Cognito users, and logout/session or token expiry as relevant.
6. Apply the application's policies, roles, tenant membership, and access rules separately; a valid Cognito identity does not by itself grant application permissions.

The package migration adds a nullable indexed subject column (default: `sub`), not a unique constraint. This is compatible with existing user tables and avoids imposing a potentially failing uniqueness migration on pre-existing data. The application should nevertheless prevent the same non-null Cognito subject from being linked to multiple local users; enforce that invariant in application logic or with a database constraint where the existing data and migration strategy permit it.

If the application owns registration/invitation or sign-in controllers, or uses a custom user model, inspect the installed implementation and preserve this identity lifecycle explicitly. Verify the actual sequence for the installed package version rather than assuming behaviour from this guide.

## 5. Choose the routes, controllers, and views integration model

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
use Ellaisys\Cognito\AwsCognito;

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

## 6. Implement authentication workflows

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

## 7. Keep application responsibilities in the right place

The consuming application remains responsible for its business domain. This commonly includes:

- Authorization policies, roles, permissions, and access decisions.
- Application-specific profile and business data.
- Tenant membership and application-specific account lifecycle rules.
- Application workflows triggered by registration, login, verification, MFA, or account changes.
- Presentation, navigation, user experience, and application-specific validation.
- Application-specific logging, auditing, and operational integration.

These are guidelines, not an absolute separation. For example, registration lifecycle, identity mapping, attribute synchronization, MFA policy, and authentication orchestration may involve both Cognito and the application. Inspect the package's existing behaviour and extension points, then decide where each responsibility belongs.

Do not treat successful Cognito authentication as proof that a user is authorized to perform an application action. Apply the consuming application's authorization rules independently.

## 8. Security and operational considerations

- Keep AWS credentials and Cognito app-client secrets out of source control and client-side code.
- Use secure transport and the consuming application's appropriate production session and cookie settings.
- Protect access and refresh tokens; do not expose them in URLs, browser-visible diagnostics, or logs.
- Apply authorization checks to protected application routes and actions, including custom routes.
- Handle authentication challenges, MFA, passkeys, token expiry, and failures without leaking secrets or unnecessary account information.
- Validate custom request handling and maintain consistent, intentional API response formats.
- Review the Cognito User Pool and app-client settings alongside Laravel configuration; a correct setting in one layer does not compensate for an incompatible setting in the other.

## 9. Verify the integration in the consuming application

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

## 10. Documentation and uncertainty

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
