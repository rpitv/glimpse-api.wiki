Types (also called entities or resource types) are the containers for all data handled by Glimpse. Each type has at least three necessary files:

- `type_name.entity.ts` - File defining the type and its properties
- `type_name.resolver.ts` - GraphQL resolver for the type
- `type_name.module.ts` - NestJS module that provides the resolver file

The GraphQL module will detect all resolvers provided by modules that are imported in the root module.

# Type Definition

In the `type_name.entity.ts` file, your exported class must be annotated with `@ObjectType()` for GraphQL to include it in the generated schema. Similarly, each field which you want to be accessible within the schema should be annotated with the [`@Field`](https://docs.nestjs.com/graphql/resolvers) decorator. This will generate the default GraphQL resolver for the field. If you instead want to implement your own resolver logic for the field, do not annotate with `@Field`, and create your resolver within the `type_name.resolver.ts` file.

> ℹ️ All fields within our GraphQL schema are nullable, even if they are not nullable within the database. This lets us selectively return properties based on a user's permissions, and simply return `null` if the user doesn't have permission for a field, rather than throwing an error.

In addition to the `@Field` annotation, you probably also want to use annotations from the `class-validator` package. This is an easy way to validate a user's input. Read the [Input Types](https://github.com/rpitv/glimpse-api/wiki/Types#Input-Types) section for more information.

Most of our types are based on a type found within the database, and therefore we often extend Prisma's generated model of the type to allow for easy integration with Prisma. This is not required, and if your type is not stored within the database, then your class does not have to extend anything.

As a final note, all of our classes may have the static readonly property `modelName`, which is equal to their subject name within CASL. This is only necessary if for some reason you'd like the CASL subject name to differ from the actual class name. Otherwise, the class name itself is used as a fallback.

# Resolver Definition

# Input Types
