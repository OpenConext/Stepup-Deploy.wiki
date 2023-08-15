Welcome to the OpenConext Stepup wiki!
--------------------------------------

This wiki contains an overview of OpenConext Stepup. Following the [documentation policy](Documentation-Policy), documentation that has a close relationship to one of the components is kept in the repository of that component.


Documentation Index
-------------------

- [Application Flows](Application-Flows) ...
- [Design Documentation](Design-Documentation) ...
- [License and Copyright](License-And-Copyright)
- [OpenConext EngineBlock Configuration](OpenConext-EngineBlock-Configuration)
- [Requests for comments (RFCs)](RFCs)

Related Repositories
--------------------

### Stepup Applications

All the applications (aka components) that can be deployed as part of OpenConext Stepup:
- [OpenConext/Stepup-SelfService](https://github.com/OpenConext/Stepup-SelfService) - The user self-service registration application
- [OpenConext/Stepup-RA](https://github.com/OpenConext/Stepup-RA) - The RA administration application
- [OpenConext/Stepup-Gateway](https://github.com/OpenConext/Stepup-Gateway) - The Stepup SAML proxy
- [OpenConext/Stepup-Middleware](https://github.com/OpenConext/Stepup-Middleware) - The Middleware required for Stepup-SelfService, Stepup-RA and Stepup-Gateway.
- [OpenConext/Stepup-tiqr](https://github.com/OpenConext/Stepup-tiqr) - The [Tiqr](https://tiqr.org) [GSSP](https://github.com/OpenConext/Stepup-Gateway/tree/develop/docs/GSSP.md) IdP
- [SURFnet/oath-service-php](https://github.com/SURFnet/oath-service-php) - OATH keyserver for [Tiqr](https://tiqr.org)

### Stepup Deployment

The project includes Ansible playbooks for setting up and managing a complete OpenConext Stepup production infrastructure. There are also projects for building release tarballs of the Stepup Applications and a project for creating a test or development setup using Vagrant.

- [OpenConext/Stepup-Deploy](https://github.com/OpenConext/Stepup-Deploy) - Ansible playbooks for setting up and managing a OpenConext Stepup infrastructure. This is also the focal point for information and documentation about OpenConext Stepup.
- [OpenConext/Stepup-VM](https://github.com/OpenConext/Stepup-VM) - Project to use Vagrant to do a local Stepup installation for testing and development
- [OpenConext/Stepup-Build](https://github.com/OpenConext/Stepup-Build) - Project to create the build VM used to create the tarballs for deploying the [Stepup Applications](#stepup-applications)

### Libraries

Libraries that are used by the [Stepup Applications](#stepup-applications) and that are maintained as part of OpenConext Stepup:
- [OpenConext/Stepup-Middleware-client](https://github.com/OpenConext/Stepup-Middleware-client)
- [OpenConext/Stepup-Middleware-clientbundle](https://github.com/OpenConext/Stepup-Middleware-clientbundle)
- [OpenConext/Stepup-saml-bundle](https://github.com/OpenConext/Stepup-saml-bundle)
- [OpenConext/Stepup-bundle](https://github.com/OpenConext/Stepup-bundle)
- [OpenConext/Stepup-u2f-bundle](https://github.com/OpenConext/Stepup-u2f-bundle)
- [SURFnet/yubikey-api-client-bundle](https://github.com/SURFnet/yubikey-api-client-bundle)

__Abandoned__
- [SURFnet/messagebird-api-client-bundle](https://github.com/SURFnet/messagebird-api-client-bundle)


More Information
----------------

### CHANGELOG

The [CHANGELOG](https://github.com/OpenConext/Stepup-Deploy/blob/develop/CHANGELOG) in the Stepup-Deploy repo lists the changes of not only the deployment scrips, but also the changes in the [Stepup Applications](#stepup-applications).

### Pivotal Issue tracker

Much of the development discussions take place outside github in a pivotal tracker: https://www.pivotaltracker.com/n/projects/1163646

### Openconext.org

The [Stepup project](https://openconext.org/stepup/) page on the [openconext.org](https://openconext.org) website.

### SURFnet / SURFconext

SURFnet uses OpenConext (Stepup) to offer SURFconext (Strong Authentication) to its constituency. To that end it provides extensive documentation aimed at Identity Providers, Service Provides and users of the service in the SURFconext Strong Authenticaton section of the [Get Conexted wiki](https://wiki.surfnet.nl/display/surfconextdev/SURFconext+Strong+Authentication).

The [SURFconext Strong Authenticaton product page](https://www.surf.nl/en/services-and-products/surfconext/what-is-surfconext/surfconext-strong-authentication/index.html).

There is an [animation](https://www.surf.nl/en/knowledge-base/2015/animation-surfconext-strong-authentication.html) introducing SURFconext Strong authentication.

The study (2012) a the root of the development of the Stepup software: https://www.surf.nl/en/knowledge-base/2012/report-step-up-authentication-as-a-service.html

TNC 2017 presentation "Step-up authentication and the art of creative SAML proxying" about the SAML concepts used in Stepup: https://tnc17.geant.org/core/presentation/44

Study on "Remote vetting" of users: https://www.surf.nl/binaries/content/assets/surf/nl/kennisbank/2018/201804_report_remote_vetting_for_surfconext_strong_authentication.pdf
