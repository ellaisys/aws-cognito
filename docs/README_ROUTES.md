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

The API and web route groups expose related authentication workflows, but their HTTP methods, paths, and controller actions are not identical. The lists below reflect the package route definitions. They show the default prefixes; change them with `AWS_COGNITO_API_PREFIX` and `AWS_COGNITO_WEB_PREFIX` as needed.

The validations are built in and API response format is standardized.

> [!IMPORTANT]
> It is recommended to use the request headers have `content-type` and `accept` as **application/json**. This will ensure that the API response is in JSON format.

```text
# Default API prefix: /api/cognito
# The API prefix is configurable with AWS_COGNITO_API_PREFIX.

POST      /register
POST      /register/verify
POST      /register/resend-code

POST      /login
POST      /login/srp
POST      /login/challenge
GET       /login/passkey/challenge
GET       /login/passkey/challenge/{challengeName}
POST      /login/passkey/challenge

POST      /password/forgot
POST      /password/reset
POST      /token/revalidate

# Authenticated routes (aws-cognito middleware)
POST      /user/invite
POST      /user/changepassword
GET       /user/profile

GET       /user/mfa/activate
POST      /user/mfa/activate/{code}
POST      /user/mfa/deactivate
POST      /user/mfa/enable
POST      /user/mfa/disable

GET       /user/passkey/start
POST      /user/passkey/complete
DELETE    /user/passkey

PUT       /logout
PUT       /logout/forced
POST      /token/refresh

GET       /device
POST      /device
PUT       /device/{deviceKey}
DELETE    /device/{deviceKey}
```


### *Web Routes*

The web routes are wired to the package controllers and Blade views. The routes below reflect the default web prefix and route definitions. The views can be 

```text
# Default web prefix: /cognito
# The web prefix is configurable with AWS_COGNITO_WEB_PREFIX.

GET       /register
POST      /register
GET       /register/verify
POST      /register/verify
GET       /register/resend-code
POST      /register/resend-code

GET       /password/forgot
POST      /password/forgot
GET       /password/reset
POST      /password/reset

GET       /login
POST      /login
POST      /login/srp
POST      /login/auth-challenge
GET|POST  /login/token/revalidate
GET|POST  /login/{step}
POST      /login/passkey/challenge

# Authenticated routes (aws-cognito middleware)
GET       /home
POST      /session/refresh
POST      /logout
POST      /logout/forced

GET       /user/changepassword
POST      /user/changepassword
GET       /user/invite
POST      /user/invite

GET       /user/mfa/activate
POST      /user/mfa/verify
POST      /user/mfa/deactivate
POST      /user/mfa/enable
POST      /user/mfa/disable

POST      /user/passkey/start
POST      /user/passkey/complete
DELETE    /user/passkey

GET       /user/device
POST      /user/device
PUT       /user/device/{deviceKey}
DELETE    /user/device
```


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