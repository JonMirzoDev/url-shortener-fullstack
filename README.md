# URL Shortener - Fullstack TypeScript Capstone

Shorten URLs, track every click, see which markets are hottest.

## Status

🚧 In active development as a fullstack TS deep-dive. Targeting AWS-deployed v1 by end of Q3 2026.

## Tech stack

- **Frontend:** Next.js 16 (App Router, RSC), React, TypeScript
- **Backend:** Node.js, NestJS, TypeScript
- **Database:** PostgreSQL with Prisma
- **Infra:** Docker, AWS (ECS Fargate, RDS, S3, CloudFront), AWS CDK
- **CI/CD:** GitHub Actions
- **Testing:** Vitest, React Testing Library, Jest, Supertest, Playwright
  
## Architecture
_Architecture diagram and design write-up coming at end of Phase 3._

 ## Roadmap

  | Month | Focus | Deliverable |
  | --- | --- | --- |
  | 1 | Node.js + APIs + Postgres + Auth | REST API with auth, running locally via Docker Compose |
  | 2 | NestJS, microservices, testing, CI | Two services + queue, ~70% test coverage, green CI |
  | 3 | AWS deployment + IaC + capstone polish | Public AWS deployment, CDK-managed, Lighthouse-tuned |

  ## Local development

  _To be added once the monorepo is bootstrapped (Week 1)._

## License

MIT - see [LICENSE](./LICENSE).