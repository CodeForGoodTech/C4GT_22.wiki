Welcome to the projects page. We encourage candidates to come up with their own project idea.
Join our Slack Channel and stay tuned for updates.


# Mentors

Interested in becoming a mentor? Please reach out to us!

#### Proposals so far:

* [Shruti Agarwal](https://github.com/Shruti3004)
* [Chakshu Gautam](https://github.com/ChakshuGautam)
* [Radhay Anand](https://github.com/radhay-samagra)
* [Charanpreet Singh](https://github.com/charanpreet-samagra)


***

# Project Proposals

Please edit this wiki/reach out to us to add more proposals for Code-X 2022.

1. [UCI PWA](https://github.com/Samagra-Development/Code-X/wiki/Code-X-2022#uci-pwa)
2. [UCI Signal](https://github.com/Samagra-Development/Code-X/wiki/Code-X-2022#uci-signal-integration)
3. [DOC Generator](https://github.com/Samagra-Development/Code-X/wiki/Code-X-2022#doc-generator)
4. [Admin for Sunbird RC](https://github.com/Samagra-Development/Code-X/wiki/Code-X-2022#admin-for-sunbird-rc)
5. [YAUS](https://github.com/Samagra-Development/Code-X/wiki/Code-X-2022#yaus)
6. [Govtech ML model deployment toolchain](https://github.com/Samagra-Development/Code-X/wiki/Code-X-2022#govtech-ml-model-deployment-toolchain)
7. [OAuth2 Proxy - Provider Configuration for Fusionauth](https://github.com/Samagra-Development/Code-X/wiki/Code-X-2022#oauth2-proxy---provider-configuration-for-fusionauth)

## UCI PWA

#### Brief Explanation
The Unified Communications Interface (UCI) aims to democratize the use of different communication channels such as WhatsApp, Telegram, SMS, email and more for governance use cases through a standard configurable manner that is reusable and scalable across all governance use cases.

#### Features to be Implemented
1. Continue work on [PWA React repo](https://github.com/samagra-comms/uci-pwa)
  - Bring in new features
  - New design patterns

#### Expected Results
Bringing UCI + Notif interface towards completion

@Shruti, add difficulty level, type of problem statement

| Category | Rating |
| :-- | :-- |
| Low Hanging Fruit | - |
| Risk/Exploratory | * |
| Fun/Periphial | *** |
| Core Development | ** |
| Project Infrastructure | *** |
| Possible mentors | Shruti, Chakshu |
| Project size | 175 hour |

***

## UCI Signal Integration

### Brief Explanation
The Unified Communications Interface (UCI) aims to democratize the use of different communication channels such as WhatsApp, Telegram, SMS, email and more for governance use cases through a standard configurable manner that is reusable and scalable across all governance use cases. Signal is an open source messaging platform. This project will enable UCI to use signal frontends as a message distribution frontend.

### Features to be Implemented
1. Ideation and prototyping of using Signal as a `Channel` in UCI. The [Signal Server](https://github.com/signalapp/Signal-Server) will be replaced with UCI.
2. Creation of Signal Adapter based on UCI messaging [spec](https://samagra-development.github.io/docs/docs/XMessageSpec)
3. Deployment scripts using Docker of 1 and 2 on Samagra Servers.

### Expected Results
1. Signal as a channel for UCI. 

| Category | Rating |
| :-- | :-- |
| Low Hanging Fruit | - |
| Risk/Exploratory | *** |
| Core Development | ** |
| Project Infrastructure | * |
| Possible mentors | Shruti, Chakshu |
| Project size | 350 hours (2 months fulltime) |

***

## DOC Generator

### Brief Explanation
This DOC generator is a plugin-based service that will help in generating reports, docs, pdfs, from various data sources and in any required format and layout. The Design Doc can be found [here](https://docs.google.com/document/d/1aX9OL_LKnkAojXyfvYLjSxXoUnhlYMjVkO9Obr0Fh0E/edit)

### Features to be Implemented
1. Implementing a plugin for 
    - Verifiable Credentials QR Code generation (similar to https://verify.cowin.gov.in/) from JWT encoded data.
    - Google Docs as a output
    - [PDF Make Plugin](http://pdfmake.org/#/)
2. Implementing a Template and Doc Management admin that allows for the creation of templates and creating a pipeline for connecting it with a plugin.

| Category | Rating |
| :-- | :-- |
| Low Hanging Fruit | - |
| Risk/Exploratory | *** |
| Core Development | ** |
| Project Infrastructure | * |
| Possible mentors | Radhay |
| Project size | 350 hours (2 months fulltime) x 2 (One for each feature)|

***

## Admin for Sunbird RC

### Brief Explanation
[X-Admin](https://github.com/Samagra-Development/x-admin) an open-source, low-code framework to create internal admin tools for governance use cases. [Sunbird RC](https://docs.sunbirdrc.dev/) is an open-source software framework for rapidly building electronic registries, enable attestation capabilities, and build verifiable credentialing with minimal effort. This project is aimed at creating an auto generated registry management tool.

### Features to be Implemented
1. AST Generation for Sunbird RC Config.
2. Parser to auto generate code for X-Admin.

| Category | Rating |
| :-- | :-- |
| Low Hanging Fruit | - |
| Risk/Exploratory | *** |
| Core Development | ** |
| Project Infrastructure | * |
| Possible mentors | Shruti, Chakshu |
| Project size | 350 hours (2 months fulltime)|

***

## YAUS

### Brief Explanation
[YAUS](https://github.com/Samagra-Development/yaus) an open-source service for generating short URL. The end goal is to create a platform like https://branch.io/ for Government.

### Features to be Implemented
1. Link Manager (Admin) for YAUS. This will allow for a UI based generation of bulk links, managing liveness, and will show clicks for all links. This will include ACL based access to links based on Organization. 
2. Speed improvements on the cache layer by tailoring Apollo Cache.
3. Refactoring code from Fastify to NestJS Framework with Fastify.
4. Implementing a JS SDK so that the functionality can be embedded in a microservice.

| Category | Rating |
| :-- | :-- |
| Low Hanging Fruit | - |
| Risk/Exploratory | *** |
| Core Development | ** |
| Project Infrastructure | * |
| Possible mentors | Shruti, Chakshu |
| Project size | 350 hours (2 months fulltime)|

***

## Govtech ML model deployment toolchain

### Brief Explanation
Datagov is aimed at enabling ... <to be filled>. Datagov also allows for creation of ML Models based on the underlying data. This project aims at the deployment of those to existing projects. You will be closely working with all the existing project to figure out their CI/CD pipelines and how to deploy the models with/without app updates.

### Features to be Implemented
1. ML model management spec to be created.
2. Define how the pipelines will work for various platforms (Android, PWA, Backend, etc)
3. Creation of CI/CD toolchain to deploy models in existing applications.

| Category | Rating |
| :-- | :-- |
| Low Hanging Fruit | - |
| Risk/Exploratory | *** |
| Core Development | ** |
| Project Infrastructure | * |
| Possible mentors | Shruti, Chakshu |
| Project size | 350 hours (2 months fulltime)|

***

## OAuth2 Proxy - Provider Configuration for Fusionauth

### Brief Explanation
OAuth2 Proxy - A reverse proxy and static file server that provides authentication using Providers (Google, GitHub, and others) to validate accounts by email, domain or group. What this allows is, creation of stateless microservices that are verified through a network layer. Adding FusionAuth as a provider will enable all Govtech products to not include authentication related code inside microservices, enabling to create the whole of ACL outside of a microservice.

### Features to be Implemented
1. [OAuth Provider Configuration](https://oauth2-proxy.github.io/oauth2-proxy/docs/configuration/oauth_provider/) to be added for FusionAuth in OAuth2 Proxy.
2. Help teams/applications get onboarded to the new proxy.
3. Deploy the config to the load balancer for all existing servcies.

| Category | Rating |
| :-- | :-- |
| Low Hanging Fruit | - |
| Risk/Exploratory | *** |
| Core Development | ** |
| Project Infrastructure | * |
| Possible mentors | Chakshu |
| Project size | 350 hours (2 months fulltime)|

***

# Interested in Application? - Getting Grip

* If you are interested in an application - great! We encourage your application. So the question is how to get started with the topic, just a few points:
* If you are interested in trying to make contributions, see out issues with the label [good first issue](https://github.com/Samagra-Development/Code-X). Maybe you could sort out the workflow and make a first pull request.

***

# Code-X 2022 Meetings Table

To coordinate work, we have had regular meetings for the different topics open for the community. For example for 2022, find all the Code-X calls sorted on topics. Keeping the meetings open for everyone to join.

| Topic(s) | Timings | Meeting link | ICS |
| :--- | :--- | :---: | :--- |
| General meeting | *Thursdays* 15:30 - 16:30 UTC | [Microsoft Teams]() | [.ics]() |
| Project 1 | *Wednesdays* 15:30 - 16:30 UTC | [Microsoft Teams]() | [.ics]() |
| - | - | - | - |