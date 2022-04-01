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
