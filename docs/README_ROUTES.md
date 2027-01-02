# Preconfigured Routes for Web and API Functionality

> [!NOTE]
> Last Updated: <!-- AUTO:last_updated -->2026-11-22<!-- /AUTO:last_updated -->

To help faster implementations, we have now provided with routes for web and APIs in this package. This includes Controllers, Views and updated Configuration file. We have released the **Device Authentication** feature from V2.0.6. The routes were amended.


## Contents

- [Configurations](#configurations)
- [Features](#features)
- [Routes](#routes)
    + [API Routes](#api-routes)
    + [Web Routes](#web-routes)

- [Ignore the routes and controllers](#ignore-the-routes-controllers-and-views)
- [Web Views and Components](#web-views-and-components)


## Configurations

Default Laravel configurations should work flawlessly. You can customize the package to a large extent.

You can change the API prefix by configuring `AWS_COGNITO_API_PREFIX` and the web prefix by configuring `AWS_COGNITO_WEB_PREFIX` in the .env file. The default value for both is **cognito**.

```php

AWS_COGNITO_API_PREFIX="cognito"
AWS_COGNITO_WEB_PREFIX="cognito"

```

> [!NOTE]
> In case you have published the prior cognito configuration file in your config folder, you may need to delete that and republish again. Please take backup of the cognito.php in case you have modified anything.


## Features

- [Preconfigured Routes & Controllers](#routes)
- [Web Views and Components](#web-views-and-components)


## Routes

>[!NOTE]
>Preconfigured Web and API routes are introduced as a new feature from V2.0.0.

To help faster implementations, we have now provided with routes for web and APIs in this package. This includes Controllers, Views and updated Configuration file. 

In case you want to omit this feature, add a few lines into the AppServiceProvider to ignore the routes and controllers
Refer the section: [Ignore the routes, controllers, and views](#ignore-the-routes-controllers-and-views)

You can overwrite the controllers. Just publish and modify them. The controllers for Web and APIs will be saved differently in the app/Http/Controllers directory, for finer control.

```bash
    
php artisan vendor:publish --provider="Ellaisys\Cognito\Providers\AwsCognitoServiceProvider" --tag="controllers"

```

### *API Routes*

The routes are grouped by authentication and user-management functionality. Each table maps the HTTP method and path to its package controller action; Web routes also include the Laravel route name (including the package's `cognito.` name prefix). GET routes that return a Blade page directly are identified as inline views. Paths are relative to the default prefixes; change them with `AWS_COGNITO_API_PREFIX` and `AWS_COGNITO_WEB_PREFIX` as needed. API routes do not define Laravel route names in the package route file.

The validations are built in and API response format is standardized.

> [!IMPORTANT]
> It is recommended to use the request headers have `content-type` and `accept` as **application/json**. This will ensure that the API response is in JSON format.

#### Basic Authentication

| Method | Path (under `/api/cognito`) | Controller action | Authentication |
|---|---|---|---|
| POST | `/login` | `LoginController@login` | Public |
| POST | `/login/challenge` | `LoginController@actionChallenge` | Public |
| POST | `/token/revalidate` | `RefreshTokenController@revalidate` | Public |
| PUT | `/logout` | `LoginController@actionLogout` | `aws-cognito` |
| PUT | `/logout/forced` | `LoginController@actionLogoutForced` | `aws-cognito` |
| POST | `/token/refresh` | `RefreshTokenController@refresh` | `aws-cognito` |

#### SRP Authentication

| Method | Path (under `/api/cognito`) | Controller action | Authentication |
|---|---|---|---|
| POST | `/login/srp` | `LoginController@loginSRP` | Public |

#### Passkey / FIDO2 Authentication

| Method | Path (under `/api/cognito`) | Controller action | Authentication |
|---|---|---|---|
| GET | `/login/passkey/challenge` | `WebAuthPasskeyController@challenge` | Public |
| GET | `/login/passkey/challenge/{challengeName}` | `WebAuthPasskeyController@challenge` | Public |
| POST | `/login/passkey/challenge` | `WebAuthPasskeyController@challenge` | Public |
| GET | `/user/passkey/start` | `WebAuthPasskeyController@start` | `aws-cognito` |
| POST | `/user/passkey/complete` | `WebAuthPasskeyController@complete` | `aws-cognito` |
| DELETE | `/user/passkey` | `WebAuthPasskeyController@delete` | `aws-cognito` |

#### User Registration

| Method | Path (under `/api/cognito`) | Controller action | Authentication |
|---|---|---|---|
| POST | `/register` | `RegisterController@actionRegister` | Public |
| POST | `/register/verify` | `VerificationController@verify` | Public |
| POST | `/register/resend-code` | `VerificationController@resend` | Public |

#### Password Management

| Method | Path (under `/api/cognito`) | Controller action | Authentication |
|---|---|---|---|
| POST | `/password/forgot` | `ForgotPasswordController@sendResetLinkEmail` | Public |
| POST | `/password/reset` | `ResetPasswordController@reset` | Public |
| POST | `/user/changepassword` | `ConfirmPasswordController@confirm` | `aws-cognito` |

#### Multi-Factor Authentication (MFA)

| Method | Path (under `/api/cognito`) | Controller action | Authentication |
|---|---|---|---|
| GET | `/user/mfa/activate` | `MFAController@activate` | `aws-cognito` |
| POST | `/user/mfa/activate/{code}` | `MFAController@verify` | `aws-cognito` |
| POST | `/user/mfa/deactivate` | `MFAController@deactivate` | `aws-cognito` |
| POST | `/user/mfa/enable` | `MFAController@enable` | `aws-cognito` |
| POST | `/user/mfa/disable` | `MFAController@disable` | `aws-cognito` |
| POST | `/mfa/enable` | `MFAController@enable` | `aws-cognito` |
| POST | `/mfa/disable` | `MFAController@disable` | `aws-cognito` |

#### User Management

| Method | Path (under `/api/cognito`) | Controller action | Authentication |
|---|---|---|---|
| POST | `/user/invite` | `RegisterController@actionInvite` | `aws-cognito` |
| GET | `/user/profile` | `UserController@actionGetRemoteUser` | `aws-cognito` |

#### Device Authentication

| Method | Path (under `/api/cognito`) | Controller action | Authentication |
|---|---|---|---|
| GET | `/device` | `DeviceController@list` | `aws-cognito` |
| POST | `/device` | `DeviceController@create` | `aws-cognito` |
| PUT | `/device/{deviceKey}` | `DeviceController@update` | `aws-cognito` |
| DELETE | `/device/{deviceKey}` | `DeviceController@delete` | `aws-cognito` |



### *Web Routes*

The Web routes are grouped by functionality. Each entry identifies the controller action or inline Blade view and its Laravel route name.

#### Basic Authentication

| Method | Path (under `/cognito`) | Controller action / view | Laravel route name |
|---|---|---|---|
| GET | `/login` | Inline view: `cognito::pages.auth.login` | `cognito.form.login` |
| POST | `/login` | `LoginController@login` | `cognito.action.login.submit` |
| POST | `/login/auth-challenge` | `LoginController@actionChallenge` | `cognito.action.auth.challenge.submit` |
| GET, POST | `/login/token/revalidate` | `RefreshTokenController@revalidate` | `cognito.action.session.revalidate` |
| GET, POST | `/login/{step}` | Inline view: `cognito::pages.auth.login` | `cognito.form.login.step` |
| GET | `/home` | Inline view: `cognito::home` | `cognito.home` |
| POST | `/session/refresh` | `RefreshTokenController@refresh` | `cognito.action.session.refresh` |
| POST | `/logout` | `LoginController@actionLogout` | `cognito.logout` |
| POST | `/logout/forced` | `LoginController@actionLogoutForced` | `cognito.logout_forced` |

#### SRP Authentication

| Method | Path (under `/cognito`) | Controller action / view | Laravel route name |
|---|---|---|---|
| POST | `/login/srp` | `LoginController@loginSRP` | `cognito.action.auth.srp.challenge` |

#### Passkey / FIDO2 Authentication

| Method | Path (under `/cognito`) | Controller action / view | Laravel route name |
|---|---|---|---|
| POST | `/login/passkey/challenge` | `WebAuthPasskeyController@challenge` | `cognito.action.auth.passkey.challenge` |
| POST | `/user/passkey/start` | `WebAuthPasskeyController@start` | `cognito.action.user.passkey.start` |
| POST | `/user/passkey/complete` | `WebAuthPasskeyController@complete` | `cognito.action.user.passkey.complete` |
| DELETE | `/user/passkey` | `WebAuthPasskeyController@delete` | `cognito.action.user.passkey.delete` |

#### User Registration

| Method | Path (under `/cognito`) | Controller action / view | Laravel route name |
|---|---|---|---|
| GET | `/register` | Inline view: `cognito::pages.auth.registers.register` | `cognito.form.register` |
| POST | `/register` | `RegisterController@actionRegister` | `cognito.action.register.submit` |
| GET | `/register/verify` | Inline view: `cognito::pages.auth.registers.verify` | `cognito.form.register.verify` |
| POST | `/register/verify` | `VerificationController@verify` | `cognito.action.register.verify` |
| GET | `/register/resend-code` | Inline view: `cognito::pages.auth.registers.resend` | `cognito.form.register.resend_code` |
| POST | `/register/resend-code` | `VerificationController@resend` | `cognito.action.register.resend_code` |

#### Password Management

| Method | Path (under `/cognito`) | Controller action / view | Laravel route name |
|---|---|---|---|
| GET | `/password/forgot` | Inline view: `cognito::pages.auth.passwords.email` | `cognito.form.password.forgot` |
| POST | `/password/forgot` | `ForgotPasswordController@sendResetLinkEmail` | `cognito.action.password.forgot` |
| GET | `/password/reset` | Inline view: `cognito::pages.auth.passwords.reset` | `cognito.form.password.reset` |
| POST | `/password/reset` | `ResetPasswordController@reset` | `cognito.action.password.reset` |
| GET | `/user/changepassword` | `ConfirmPasswordController@showConfirmForm` | `cognito.form.change.password` |
| POST | `/user/changepassword` | `ConfirmPasswordController@confirm` | `cognito.action.change.password` |

#### Multi-Factor Authentication (MFA)

| Method | Path (under `/cognito`) | Controller action / view | Laravel route name |
|---|---|---|---|
| GET | `/user/mfa/activate` | `MFAController@activate` | `cognito.form.user.mfa.activate` |
| POST | `/user/mfa/verify` | `MFAController@verify` | `cognito.action.user.mfa.activate` |
| POST | `/user/mfa/deactivate` | `MFAController@deactivate` | `cognito.action.user.mfa.deactivate` |
| POST | `/user/mfa/enable` | `MFAController@enable` | `cognito.action.mfa.enable` |
| POST | `/user/mfa/disable` | `MFAController@disable` | `cognito.action.mfa.disable` |

#### User Management

| Method | Path (under `/cognito`) | Controller action / view | Laravel route name |
|---|---|---|---|
| GET | `/user/invite` | Inline view: `cognito::pages.auth.invite` | `cognito.form.user.invite` |
| POST | `/user/invite` | `RegisterController@actionInvite` | `cognito.action.invite.submit` |

#### Device Authentication

| Method | Path (under `/cognito`) | Controller action / view | Laravel route name |
|---|---|---|---|
| GET | `/user/device` | `DeviceController@list` | `cognito.form.user.device.list` |
| POST | `/user/device` | `DeviceController@create` | `cognito.action.user.device.create` |
| PUT | `/user/device/{deviceKey}` | `DeviceController@update` | `cognito.action.user.device.update` |
| DELETE | `/user/device` | `DeviceController@delete` | `cognito.action.user.device.delete` |



## Web Views and Components

The package provides Laravel blade view components for handling various web interactions related to AWS Cognito. These view components have php/html blade code and javascript functions to handles multiple web components, including MFA challenge verification within your application.

If you need to overwrite the views that ship with this package, you can publish them using the vendor:publish Artisan command make required changes.

```bash
php artisan vendor:publish --provider="Ellaisys\Cognito\Providers\AwsCognitoServiceProvider" --tag="views"
```

The views reference a layout file. Modify the layout after publishing the file. If your own blade layout file has to be used, amend **AWS_COGNITO_VIEWS_LAYOUT** paramter with the name of the layout file. The default value is 'cognito::layouts.app' but you can change it to 'layouts.app' to point to your own app.blade.php in the resources/views/layouts folder.

The new version of the package should work fine, however, if you need to ignore the views, you can make the necessary changes in the AppServiceProvider. Refer the section: [Ignore the routes, controllers, and views](#ignore-the-routes-controllers-and-views)


## Ignore the routes, controllers, and views

If you would like to prevent AWS Cognito's routes and/or views from running entirely, you may use the ignoreRoutes and ignoreViews methods provided by AWS Cognito. Typically, this method should be called in the register method of your AppServiceProvider:

```php
use Ellaisys\Cognito\AwsCognito;

/**
 * Register any application services.
 */
public function register(): void
{
    AwsCognito::ignoreRoutes(); //Ignore the preconfired routes
    AwsCognito::ignoreViews();  //Ignore the views provided by the package
}
```