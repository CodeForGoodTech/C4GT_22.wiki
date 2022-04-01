### Brief Explanation
OAuth2 Proxy - A reverse proxy and static file server that provides authentication using Providers (Google, GitHub, and others) to validate accounts by email, domain or group. What this allows is, creation of stateless microservices that are verified through a network layer. 

Why? Adding FusionAuth as a provider will enable all Govtech products to not include authentication-related code inside microservices, enabling the creation and management of ACL outside of a microservice in a reusable way.

### Features to be Implemented
1. [OAuth Provider Configuration](https://oauth2-proxy.github.io/oauth2-proxy/docs/configuration/oauth_provider/) to be added for FusionAuth in OAuth2 Proxy.
2. Help teams/applications get onboarded to the new proxy.
3. Deploy the config to the load balancer for all existing services.

### Learning Path
1. [Oauth2 Proxy](https://github.com/oauth2-proxy/oauth2-proxy)
2. [Fusionauth OIDC Documenation](https://fusionauth.io/docs/v1/tech/oauth/)

*** 

| Category | Rating |
| :-- | :-- |
| Low Hanging Fruit | - |
| Risk/Exploratory | *** |
| Core Development | ** |
| Project Infrastructure | * |
| Possible mentors | Chakshu |
| Skills | Oauth2 - OIDC |
| Project size | 350 hours (2 months fulltime)|

***
