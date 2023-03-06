When you first spin up the Glimpse API, the database is going to be empty. With no permissions and no users, you will not be able to do anything with the API. You need to bootstrap your database with some initial data to make the project usable. There are a number of ways you can do this.

> ℹ️ This article assumes you have already generated your database schema. If not, read the [Prisma Migrate](https://github.com/rpitv/glimpse-api/wiki/Database#prisma-migrate) section.

# CLI

The API repository comes with a CLI which you can run via `npm run cli`. This CLI will help you in quickly bootstrapping your database with just a couple commands and is the recommended way to get started (particularly for development). Here is a preview of how to do so:

<img src="https://github.com/rpitv/glimpse-api/blob/master/cli-demo.gif" width="637" alt="Demo of the CLI">\

## Pros

- Database is bootstrapped for you with some initial groups, permissions, and a user account with just two commands.
- If not using Docker, the command works out-of-the-box.
- You can generate an admin account with a password.

## Cons

- If using Docker, you must clone this repository locally and set up your `.env` file with the `DATABASE_URL` property set.
- You must expose your database port to the CLI client machine (temporarily) to use the CLI.
- You can only create one account via the CLI (although more can be created with the GraphQL API afterwards).

# Manual

If you do not want to use the CLI, you can bootstrap the database yourself by manually inserting data, however it's going to take some more steps. You will need a PostgreSQL client to do this; any client works. In production, you'll likely want to use the `psql` command. In development, your IDE may have a database client built-in or available as a plugin.

- VS Code: [PostgreSQL Plugin](https://marketplace.visualstudio.com/items?itemName=ckolkman.vscode-postgres)
- Webstorm/JetBrains: [DataGrip](https://www.jetbrains.com/datagrip/) or [Database Tools Plugin](https://plugins.jetbrains.com/plugin/10925-database-tools-and-sql-for-webstorm)

1. Create a Group called "Guest" within the `groups` table.