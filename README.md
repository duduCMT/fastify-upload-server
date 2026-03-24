# Fastify Upload Server

[![](https://img.shields.io/badge/NodeJS--green?logo=nodedotjs)](https://nodejs.org/en)
[![](https://img.shields.io/badge/Fastify--darkgray?logo=fastify)](https://fastify.dev/)
[![](https://img.shields.io/badge/Docker--blue?logo=docker)](https://docs.docker.com/)
[![](https://img.shields.io/badge/Build%20to%20learn--white?logo=github)](#)

<!--
[![](https://img.shields.io/badge/Prisma--2D3748?logo=prisma)](https://www.prisma.io/)
-->

<!--
[![](https://img.shields.io/badge/Production-On%20Render-blue)]()
-->

## 📝 Description

TODO

## ⚡ Technologies

- [Docker](https://docs.docker.com/) to setup
- [NodeJS](https://nodejs.org/en) with Typescript
- [Fastify](https://fastify.dev/) to API
- [Biome](https://biomejs.dev/) to code organization
<!--
- [PostgresSQL](https://www.postgresql.org/) to Database
- [Prisma](https://www.prisma.io/) to Database ORM
- [Vitest](https://vitest.dev/) to Tests
  -->

## 🚩 Setup

First of all, create a `.env` file at the root of the project following the `.env.example`.

Next, proceed by configuring the node version correctly.

If you are using nvm, run:

```sh
nvm install && nvm use
```

Else, change your Node Version to `22.12.0`.

Install Dependencies With:

```sh
npm install
```

<!--
Execute the Docker Container with the following command:

```sh
docker compose up -d
```

To create the database, use the following command:

```sh
npx prisma migrate dev
```
-->

After all, if yor can run the project in developer mode, use:

```sh
npm run start:dev
```

<!--
To run the project without developer mode, use:

```sh
npm run build && npm start
```

To stop the Docker Container, run the following command:

```sh
docker compose stop
```
-->

<!--
## Prisma

To run Prisma Studio to manage the database, use the following command:

```sh
npx prisma studio
```
-->

<!--
## Tests

To run the unit tests, use the command:

```sh
npm run test
```

To view the test coverage, use the command:

```sh
npm run test:coverage
```
-->

<!--
## Notations

I'm recording here some important lessons learned during the project implementation.

## 🔎 API Documentation

See the complete API documentation in this file:

- [API Documentation](./docs/api.md)

If you use Insomnia, you can import the endpoints with examples

- [Insomnia_Fastify_Simple_Transaction_API](./docs/.json)
-->
