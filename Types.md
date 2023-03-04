Types (also called entities or resource types) are the containers for all data handled by Glimpse. Each type has at least three necessary files:

- `type_name.entity.ts` - File defining the type and its properties
- `type_name.resolver.ts` - GraphQL resolver for the type
- `type_name.module.ts` - NestJS module that provides the resolver file

The GraphQL module will detect all resolvers provided by modules that are imported in the root module.