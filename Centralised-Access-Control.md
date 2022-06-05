## GovTech Context
With the need for GovTech products across states and sectors to scale initiatives, there has been a tremendous jump in the number of tech products that citizens across user personas engage with on a daily basis. Majority of these tech products have a login for authentication and authorisation before the user can start engaging with them.

## Product Explanation
OAuth2 Proxy is a reverse proxy and static file server that provides authentication using Providers (Google, GitHub, and others) to validate accounts by email, domain or group. This enables the creation of stateless microservices that can be verified through a network layer. The goal is to add FusionAuth as a provider that will enable all GovTech products to not include authentication-related code inside microservices, enabling the creation and management of ACL outside of a microservice in a reusable way.

## Features to be Implemented
The goal is to add FusionAuth as a provider
1. [OAuth Provider Configuration](https://oauth2-proxy.github.io/oauth2-proxy/docs/configuration/oauth_provider/) to be added for FusionAuth in OAuth2 Proxy.
2. Help teams/applications get onboarded to the new proxy.
3. Deploy the config in front of the load balancer for all existing services.

## Learning Path
1. [Oauth2 Proxy](https://github.com/oauth2-proxy/oauth2-proxy)
2. [Fusionauth OIDC Documenation](https://fusionauth.io/docs/v1/tech/oauth/)
3. [Repo](https://github.com/Samagra-Development/oauth2-fa-proxy)

| Category | Rating |
| :-- | :-- |
| Difficulty | ** |
| Risk/Exploratory | *** |
| Core Development | ** |
| Skills | Oauth2 - OIDC, Golang |
| Mentors | [Chakshu](https://github.com/ChakshuGautam) |
| Project size | 200 hours |
