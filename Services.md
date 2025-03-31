# Services
| Name | Production | Stage | Info |
|------|------------|-------|------|
| www | https://www.res.radio | https://res-stage.netlify.app | website with primary user interface |
| MYSQL | https://www.viennastruggle.com | https://www.viennastruggle.com | Backend stats and logs PHPMyAdmin |
| CDN | https://res-audio.viennastruggle.at | * | audio file storage|
| CDN Usage | https://res-audio.viennastruggle.at/usage | * | Usage of streamed broadcasts |
| Sanity (deprecated) | https://resradio.sanity.io | * | Backend stats and logs |
| Prismic GraphQL | https://resradio.prismic.io/graphql | * | GraphQL interface |

# SaaS
| Provider | Domain | Info |
| ---------|--------|------|
| Netlify | https://www.netlify.com | Client Host / CI/CD
| Prismic | https://resradio.prismic.io | CMS |
| Ably | https://ably.com | Web-Socket for realtime updates (chat, stream, remote) |
| Sanity (deprecated) | https://sanity.io | Database for stats and logs |