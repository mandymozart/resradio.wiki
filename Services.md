# Services
| Name | Production | Stage | Info |
|------|------------|-------|------|
| www | https://www.res.radio | https://res-stage.netlify.app | website with primary user interface |
| CDN | https://res-audio.viennastruggle.at | * | audio file storage|
| CDN Usage | https://res-audio.viennastruggle.at/usage | * | Usage of streamed broadcasts |
| Sanity | https://resradio.sanity.io | * | Backend stats and logs |
| Prismic GraphQL | https://resradio.prismic.io/graphql | * | GraphQL interface |

# SaaS
| Provider | Domain | Info |
| ---------|--------|------|
| Netlify | https://www.netlify.com | Client Host / CI/CD
| Prismic | https://resradio.prismic.io | CMS |
| Ably | https://ably.com | Web-Socket for realtime updates (chat, stream, remote) |
| Sanity | https://sanity.io | Database for stats and logs |