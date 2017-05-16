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