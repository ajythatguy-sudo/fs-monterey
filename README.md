![Baskin](UserApp/public/logo.svg)

# Baskin · UC Santa Cruz senior project, 2023

Baskin is a social marketplace built as a team project during my senior year at UC Santa Cruz. This repository preserves our 2023 work.

## My contribution

I worked across all three applications and the four backend services. I wrote much of my implementation and test code by hand, from the Next.js interfaces through the GraphQL APIs and database layer. My work included writing and debugging tests for the UI and service endpoints alongside the team.

## A guide to the code

| Area | Where to start |
| --- | --- |
| User, admin and moderation interfaces | [UserApp](UserApp), [AdminApp](AdminApp), [ModeratorApp](ModeratorApp) |
| Accounts and product listings | [AccountService](AccountService), [ProductService](ProductService) |
| Images and messaging | [ImageService](ImageService), [MessageService](MessageService) |
| Automated tests | Jest, React Testing Library and Supertest in the app and service folders |

The setup notes below reflect the original course environment. Dependencies and tooling may have changed since 2023.

## Ports

<table>
<tr><td>UserApp</td><td>3000</td></tr>
<tr><td>AdminApp</td><td>3001</td></tr>
<tr><td>ModeratorApp</td><td>3002</td></tr>
<tr><td>AccountService</td><td>4000</td></tr>
<tr><td>ImageService</td><td>4001</td></tr>
<tr><td>ProductService</td><td>4002</td></tr>
<tr><td>MessageService</td><td>4003</td></tr>
</table>

## Usage

Set a JWT Master Secret:

```
export ACCESS_TOKEN=some-long-secret-more-complex-than-this
```

For all micro services that use Postgres
(AccountService, ProductService, MessageService)
set environment variables:

```
POSTGRES_DB=dev
POSTGRES_USER=some-user
POSTGRES_PASSWORD=some-password
```

- Install all node packages: `npm run cis`
- Lint all code: `npm run lints`[^1]
- Start all databases: `npm run docker-up`
- Run all tests: `npm run tests`
- Start all development servers: `npm run dev`
- Stop all databases: `npm run docker-down`

[^1]: [.eslintrc](.eslintrc) is a single source of truth for the entire monolith
