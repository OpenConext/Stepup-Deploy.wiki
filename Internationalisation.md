# Internationalisations

## Introduction

Currently all user-facing Stepup applications (Stepup-SelfService, Stepup-RA, Stepup-Gateway and Stepup-tiqr) have been translated to British English (en_GB) and Dutch (nl_NL). The Symfony applications (SS, RA and GW) can be translated through JMSTranslationBundle's translation UI. This documentation describes the procedure for the Symfony apps only.

## JMSTranslationBundle's translation UI

When running a user-facing Stepup application in development environment (dev), JMSTranslationBundle's translation UI is accessible through `https://application.tld/app_dev.php/_trans`. In other environments, this UI is not accessible. Translation modifications made through this UI are persisted immediately.

When you add new translations keys to the application, JMSTranslationBundle can automatically extract these and add them to the translation XLIFF files. This extraction process can be run by executing `./bin/extract-translations.sh`. The new keys can then be translated in the UI.

## Changing translations for an existing locale

Changes to translations for existing locales can be made through JMSTranslationBundle's translation UI.

## Adding a new locale

Adding a new locale is somewhat more arduous. To add a locale, the following four steps must be performed. They are describes in more detail below

- the locales parameter must be updated with the new locale;
- the locale string must be translated in StepupBundle;
- all translation keys for the new locale must be translated;
- update the configuration of the applications

### Update the locales parameters

Throughout all applications, including the Middleware, the locales parameter in parameters.yml must be updated to include the new locale string.

### Translate the locale string in StepupBundle

In src/Resources/views/translations.twig, add a translation key for the new locale. Assuming the new locale is `fi_FI`, add the line:
`{{ 'locale.fi_FI'|trans }}`

Update all applications, including the Middleware (merely for consistency's sake), to the new version of StepupBundle.

### Translate all keys for the new locale

In all user-facing applications, extract the new translation keys by executing `./bin/extract-translations.sh`. The new keys can be translated in JMSTranslationBundle's translation UI. Note that the locale string added in the section before has, up to this point, been translated in that locale's language, ie. 'locale.nl_NL' is translated to "Nederlands"  in all locales.

### Update the configuration of the applications

The apps contains per locale configuration of email templates and URLs to manuals. These should be updated with the key for the new locale:
- Stepup-Middleware: Translate the e-mail templates in the Middleware's configuration. This step is only required (though advisable) when the new locale is to be the default locale.
- The RA and SelfService contain per locale configuration in their config

## Stepup-Tiqr

TODO: Describe translation proces of STepup-Tiqr

## Localisation

In order to display the applications in the correct language, a shared cookie is used. This cookie can be configured to work with a wildcard domain (e.g. `.vm.openconext.org`) which allow all applications hosted on that domain to use the same cookie to determine the locale to use for translations.

### Self-Service and RA

The self-service and RA use a similar approach for determining the locale to use: for each request, the locale is determined based on the following flow:

1. If there is a logged in user (an Identity), set the locale based on the preference of that Identity. If not, continue.
1. Attempt to select a locale based on the preferences of the user as configured in the browser and the available locales and use that. If no match is found, continue.
1. Use the default configured locale.

Both applications, when showing a UI, require a logged in and thus identified user. Based on the user credentials, the Identity can be determined and with that, the stored preferred locale can be retrieved. When the user logs in for the first time in the Self-Service, the second step can be used. When that happens, the selected preferred locale is persisted for the new Identity when that Identity is created (see the [`SamlProvider`](https://github.com/OpenConext/Stepup-SelfService/blob/develop/src/Surfnet/StepupSelfService/SelfServiceBundle/Security/Authentication/Provider/SamlProvider.php#L89) in the Firewall).
Both applications allow the changing of the locale through the interface. When the user does that, the change is sent to the Middleware as a command (see the [`ExpressLocalePreferenceCommand`](https://github.com/OpenConext/Stepup-Middleware-clientbundle/blob/develop/src/Surfnet/StepupMiddlewareClientBundle/Identity/Command/ExpressLocalePreferenceCommand.php) in the Middleware-clientbundle) which in the Middleware is handled (see [`ExpressLocalePreferenceCommand`](https://github.com/OpenConext/Stepup-Middleware/blob/develop/src/Surfnet/StepupMiddleware/CommandHandlingBundle/Identity/Command/ExpressLocalePreferenceCommand.php) in the Middleware). This leads to a change of state that ensures emails etc. are sent in the preferred locale of the Identity.

In all cases, when the application sends a response to the browser, the locale preference is set in the locale cookie. If the locale preference has not changed, the cookie is still updated to update the expiration. This ensures that the locale preference is updated for all applications.

### Gateway

The gateway has no notion of "logged in users" nor of "identities" and uses a different mechanism. When a request is received the following flow is used:

- attempt to verify if a second factor has been selected. If not, stop trying to select a locale.
- attempt to fetch the selected second factor.  If not found, stop trying to select a locale (this situation can occur when for example a user has a selected second factor, use that to start the second factor verification and then during the verification the second factor is revoked).
- Use the configured preferred locale (this is projected based on events resulting from the handling of the commands mentioned in the previous section).

Special consediration is given to the situation when a user has been proxied through the Gateway, and a SAMLResponse is received or when a SecondFactorOnly Request is sent.
When a LoA > 1 is requested, the Gateway attempts to select a matching Second Factor. When a matching Second Factor is found, it [is stored](https://github.com/OpenConext/Stepup-Gateway/blob/67de75142462ba72a769cc5243c848633634d7b0/src/Surfnet/StepupGateway/GatewayBundle/Controller/SecondFactorController.php#L109) in the [`ResponseContext`](https://github.com/OpenConext/Stepup-Gateway/blob/develop/src/Surfnet/StepupGateway/GatewayBundle/Saml/ResponseContext.php#L223-L228) which saves the preferred locale in the statehandler (a wrapper around the session). This causes the locale cookie to be set to the preferred locale of the current selected second factor. This ensures that for example GSSP Second Factors (e.g. Tiqr) are displayed in the locale of the user that is authenticating.

This does also mean that if the user that during the proof of posession in a vetting procedure has a different preferred locale than the RA, the cookie of the RA (the logged in user) is changed to the value of the person being vetted (the authenticating user) when using a GSSP. When the second factor verification in the GSSP has been completed, the Gateway reponds to the RA. Here the flow documented above is being used, where the first check is using the locale of the logged in Identity (the RA). This changes the locale back to the preferred locale of the RA.
