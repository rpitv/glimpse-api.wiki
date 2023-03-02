# Overview

Authorization in the Glimpse API takes advantage of GraphQL directives to apply [CASL](https://casl.js.org/v6/en/guide/intro) rules. Directives allow you to perform actions before and after the resolver is called. Directives also allow you to transform the response before sending it to the client.

Glimpse's authorization flow is handled by the files located in the [`/src/casl`](https://github.com/rpitv/glimpse-api/blob/master/src/casl/) directory.
- `casl.module.ts` - The CASL module which can be imported into other [NestJS modules](https://docs.nestjs.com/modules), allowing you to use CASL services within those modules.
- `casl-ability.factory.ts` - A [NestJS Provider](https://docs.nestjs.com/providers) that allows you to generate CASL abilities for a given user. This is done immediately for you within the CASL interceptor.
- `casl.interceptor.ts` - An NestJS interceptor that sets up the user's CASL permissions before processing an HTTP request.
- `casl.plugin.ts` - An Apollo plugin that sets up the user's CASL permissions before processing a GraphQL request.
- `casl.helper.ts` - A NestJS Provider with a number of helper functions for CASL rules checks. Primarily, this class includes methods to test CASL abilities against Rules, and is used within the CASL interceptor.
- `rules.decorator.ts` - `@Rule` decorator; type-safe wrapper around the GraphQL `@rule` directive.
- `rule.directive.ts` - A class containing definitions for the GraphQL `@rule` directive. These directives can be applied to resolvers to easily define required permissions for a given resource. Underlying mechanism used by `rules.decorator.ts`.

Authorization for non-GraphQL contexts (e.g. HTTP) is currently not supported. If you believe that you need this functionality for future features of the API, please read the dropdown below. Otherwise, if you only care about authorization in GraphQL contexts, then carry on!

<details>
<summary>Authorization in HTTP contexts</summary>

<hr>

When originally building the authorization system for the Glimpse API, everything was built on NestJS interceptors which, similarly to directives, allow you to perform logic before and after requests. NestJS is designed with RESTful applications in mind first, but still treats GraphQL as a first-class citizen. To my delight, NestJS interceptors are purported to work perfectly within GraphQL contexts as well as the typical HTTP contexts. Instead of just intercepting the whole initial HTTP GraphQL request, interceptors appeared to be capable of intercepting at the resolver-level. This would have been perfect for our application, as it would allow us to have a single `@Rule` interceptor within our code that can be applied to either GraphQL resolvers or classical HTTP endpoints, and the blackbox behavior would remain the same.

This worked well for a while, but unfortunately once it came time to implement and test nested relational resolvers, I quickly realized that NestJS interceptors weren't going to cut it. [NestJS interceptors can only be applied to top-level resolvers within the built-in `Query`, `Mutation`, and `Subscription` types](https://github.com/nestjs/graphql/issues/320). Bummer!

The backup plan was to ultimately split the way in which rules are applied into two systems: GraphQL directives for GraphQL contexts, and continue to use NestJS interceptors for HTTP contexts. Under the hood, both systems would still call the same functions to handle permission checks. This works, however a few minor shortcuts were taken to get the old interceptor-based system working seamlessly with the new directive-based system. 

At this point in the life of the API, there is no need for authorization within HTTP contexts. It was going to be there and ready to go with the interceptors in case it was needed, however with the departure from the interceptors system for GraphQL contexts, it did not make sense to spend time polishing and testing a feature which we may never use. For this reason, the `@Rule` decorator now only supports GraphQL resolvers. If a valid use-case for rules in HTTP contexts comes up in the future, open an issue to update the `@Rule` decorator to support both GraphQL and HTTP contexts.

<hr>
</details>

# `@Rule` Decorator

Rules are applied to GraphQL resolvers using the `@Rule` decorator. This decorator is in fact just a wrapper around the GraphQL `@rule` directive, which provides some features not available when using the `@rule` directive directly:

- Automatic rule handler registration
- Abstraction of rule handler IDs
- Type safety

This might not mean much to you right now, so let's go through how the `@Rule` decorator works under the hood.

## Rule Handlers

Each rule is defined using a `RuleHandler`. A `RuleHandler` is defined as:

```ts
type RuleHandler<T = any> = (
    context: ExecutionContext | GraphQLResolverArgs,
    rule: RuleDef,
    next: () => Observable<T>,
    caslHelper: CaslHelper
) => Observable<T>;
```

Rule handlers are responsible for executing checks based on the current context (e.g. the user's permissions). If permission checks pass, then the rule handler should call the next rule handler via the passed `next` function. If there are no more rule handlers to call, then the `next` function will call the actual resolver.

On the other hand, if permission checks fail, then the rule handler should set `Express.Request#passed` from the context to `false` and stop execution. Rule handlers can perform checks (and fail) after the `next` function has been called. If a rule check fails after the resolver has been called, the resolver's changes are rolled back (see [Database](https://github.com/rpitv/glimpse-api/wiki/Database/)).

> ❗Currently, each rule handler must check whether the `next` function set `Express.Request#passed` to false, and stop execution if so. These checks are not performed automatically.

Rule handlers are also passed the original rule definition, which contains the `subject` and any options. Specifically, `RuleDef` is defined as:

```ts
type RuleDef = {
    fn: RuleHandler;
    subject: AbilitySubjects | null;
    options?: RuleOptions;
};
```

`fn` will always be a reference to the handler itself. Please check the [in-code documentation](https://github.com/rpitv/glimpse-api/blob/master/src/casl/rule.decorator.ts) for the `RuleOptions` type to see what options are available.

### Registering handlers

In the GraphQL schema, we aren't able to reference these defined `RuleHandler` functions directly, or put the code inline within the `@rule` directive definition. Instead, to actually use a `RuleHandler`, it first needs to be registered and given an ID. That ID can then be used within the schema to refer to the corresponding `RuleHandler`.

To register a `RuleHandler`, you can pass the handler into the `registerHandler` function exported from `rule.decorator.ts`. This function will return the handler's ID, which is guaranteed to be unique. Optionally, you may pass in a custom ID as the second argument to this function. If a handler has already been registered with the passed ID, an Error will be thrown.

> ℹ️ Automatic IDs are generated based on a hash of the `RuleHandler`'s source code. In the event of a collision, a hash of the hash is taken until a unique ID is found.

> ℹ️ If you attempt to register a handler which has already been registered, the same ID will be returned. However, it must be a reference to the same function object in memory. If you pass in a different function which has the exact same source code, it will be registered as a second handler, despite having the same behavior.

There are a few additional utility functions exported by `rule.decorator.ts` which you may find helpful:

- `getRuleHandlerId` - Generate the ID for a handler without actually registering it.
- `getRuleHandlerForRuleType` - Get the `RuleHandler` for a built-in `RuleType` (e.g. `RuleType.ReadOne`). We will discuss `RuleType`s later.
- `getRuleHandler` - Get the `RuleHandler` function for a given ID. Returns null if no `RuleHandler` exists under the given ID.

## `@rule` Directive

The GraphQL `@rule` directive has three arguments:

- **id** - The ID of the registered rule handler to apply.
- **subject** - The subject to pass to the rule, if applicable. Can be `null` if a given rule handler doesn't expect or require a subject.
- **options** - A `RuleOptions` object with any additional options to supply to the RuleHandler. Optional.

> ℹ️ In NestJS, GraphQL directives will not appear in the final schema.

GraphQL directives are applied via the built-in decorator `@Directive` which takes the directive as a string argument. This isn't ideal, since there is no type safety or syntax highlighting. As an example, a typical rule directive may look something like this:

```ts
@Directive('@rule(id: "e089f461c834bd960178001271c8c03c", subject: User, options: { name: "Custom rule name" })')
```

As long as you register your `RuleHandler` before calling this directive, and then use the directive ID within the `Directive` call, this works fine. However, dealing with IDs isn't _IDeal_, and it'd be nice to have some type-safety and syntax highlighting.

## Bringing it all Together

The `@Rule` decorator is an abstraction of the `@rule` directive which takes care of registering handlers for you, while also providing type safety and syntax highlighting. When using `@Rule`, you do not have to worry about the underlying IDs. Instead, you can pass the handler directly.

```ts
@Rule(yourRuleHandler, User, { name: "Custom rule name" })
```

Rule handlers can also be inline:

```ts
@Rule((ctx, rule, next, caslHelper) => {
  return next();
}, User, { name: "Custom rule name" })
```

> ℹ️ The `@Rule` decorator does not currently support registering handlers under a custom ID. If this is necessary, for now you must use the `@rule` directive directly.

> ⚠️ Inline rules should only be used if you are using that rule in one location. If you do otherwise, ignoring the fact that you are copy-pasting code, you are also needlessly registering two instances of the exact same function. Instead, use one function and reference it in multiple locations, as seen in the previous example.

# Rule Types

`RuleType`s (also called rule types, or built-in rule handlers) are a shorthand, more human-readable way of referring to specific `RuleHandler`s. In general, the Glimpse API is composed of six different types of resolvers:

- Read one
- Read many
- Create
- Update
- Delete
- Count

Across Glimpse's 25+ different resource types, at least some of these six resolvers are used on all of them. Instead of importing and referring to the corresponding `RuleHandler` for each of these, the `@Rule` decorator can take in a `RuleType` instead of a `RuleHandler` as its first argument.

```ts
@Rule(RuleType.ReadOne, User, { name: "Custom rule name" })
```

The `RuleType` values are simply strings which are mapped to a `RuleHandler` internally. This allows the `CaslHelper` (and by extension, `@rule` directive) to infer the rule's name based on the `RuleType` when a name is not explicitly set within the options.

> ℹ️ `RuleHandler`s which do not correspond to a `RuleType` are sometimes referred to as "custom rule handlers".

If you find that you are using a specific rule handler very frequently, you can define a `RuleType` value for it. Simply add a value to the `RuleType` enum and then map that enum value to the handler within the `ruleHandlers` variable in `rule.decorator.ts`.

# Authorization Steps

When a user requests a protected resource, we want to verify that the user can or cannot access the resource they're requesting in as few steps as possible. Evaluating CASL rules is much cheaper than querying the database, so we evaluate a user's permissions often. There are six primary types of [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) resolvers for a generic resource type:

- Read one
- Read many
- Create
- Update
- Delete
- Count

> ℹ️ For most of the remainder of this article, we're going to talk about performing these actions against a "Production" type resource, however the same concepts apply to all types of resources. Before reading further, it may be helpful to read the article on [CASL authorization](https://github.com/rpitv/glimpse-api/wiki/CASL-Integration).

## Read One

Reading a single record from the database is perhaps the simplest action when it comes to authorizing a user.

1. Check the user has permission to read at least one field on at least one Production.
2. Check the user has permission to read all the requested fields on at least one Production.
3. Get the Production from the database (done by the resolver).
4. Check user has permission to read at least one field on this specific Production.
5. Check the user has permission to read all the requested fields on this specific Production.

Step 2 requires knowledge of which fields the user has requested. This is only possible in a GraphQL context, since the requested fields are supplied in the request body. For HTTP requests, step 2 is skipped. Step 5 will catch any authorization issues that step 2 would have otherwise caught, however as we stated before, database queries are expensive, and we want to avoid them.

By the same token, "requested fields" in an HTTP context is going to be all of the fields within the object returned from the method handler in step 3. Unlike GraphQL, specific fields cannot be requested, and therefore all fields returned by the method handler will subsequently be returned to the user if their authorization checks pass.

## Read Many

Reading multiple records in a single query is more complex than a single record. Not only do we now have to check each record within a returned array, but we also need to verify the user has permission to use any provided filter and sort inputs.

1. Check the user has permission to read at least one field on at least one Production.
2. Check the user has permission to read all the requested fields on at least one Production.
3. Check the user has permission to read the fields used to filter the response for at least one Production.
4. Check the user has permission to unconditionally read the fields used to order the Productions.
5. Get the Productions from the database (done by the resolver).
6. Check user has permission to read at least one field on each Production.
7. Check the user has permission to read all the requested fields on each Production.
8. Check the user has permission to read the filtered values on each Production.
9. Check the user has permission to read the ordering values on each Production.

### Filtering

In this case, steps 1 and 2 are exactly the same as steps 1 and 2 from the singular read case. After that, though, things change. Now that the user is able to filter the Productions included in the response, not only do they need permission to read the fields they actually requested, but they also need permission to read the fields which they are filtering by, even if those fields are not included in the actual response. 

As an example, if the user wants to get all Productions which are live, they may provide a filter object such as `{ "live": { "equals": true } }`. However, in a GraphQL context, they may not request the "live" field to be included in the response. In fact, they probably won't: they can infer that for all the returned Productions, the "live" value would be true based on their filter, so they don't need to explicitly request it. In an HTTP context, this may not make as much sense, since the "live" value will likely be included in the response anyway. However, this is ultimately up to the method handler's implementation, so we must perform the check regardless.

Step 3 is responsible for checking that the user is authorized to read the field(s) used to filter the response on at least one Production. You may think that it'd also make sense to make sure that the user can also read the field values used in the filter, however Glimpse's filtering system is a subset of [Prisma's filtering system](https://www.prisma.io/docs/concepts/components/prisma-client/filtering-and-sorting), which allows the user to not just filter based on equality, but also mathematical comparisons (<, >, <=, >=) and substring searching. We cannot easily check these permissions without a literal value, so it turns out in this case it is usually better to perform the value checks after the resolver/method handler has returned values (step 8).

### Sorting

For the same reasons as we listed above, when the user applies a filter, the user must also have permission to read the fields which they use to sort by. Sorting introduces an additional problem we didn't have with filtering, though; particularly when used in combination with pagination. Imagine you have three records in your database:

```json
[
  {"name": "Production 1", "secret": 7, "public": true},
  {"name": "Production 2", "secret": 8, "public": false},
  {"name": "Production 3", "secret": 9, "public": true}
]
```

And imagine the user has permission to read "name" on all Productions, but only "secret" on Productions which are public. If the user requests the field "name" and orders "secret" in descending order, this would normally throw a Forbidden error in step 9, when it's realized that the user doesn't have permission to read "secret" on Production 2. However, if the user uses pagination to request only one document at a time, they would only get a Forbidden error on the second page (i.e., when requesting Production 2). From this, they can infer that Production 2 must have a secret value between 7 and 9. If secret values are unique integers, then they are able to conclusively infer that Production 2 has a secret value of 8. To solve this issue, the user is not allowed to order by fields which they have any conditional permissions against.

## Create

WIP

- Check the user has permission to create at least one field on objects of the given type
- Check the user has permission to create all the supplied fields on objects of the given type
- Tentatively create the object via a transaction
- Check the user has permission to create at least one field on the object
- Check the user has permission to create all the fields on the object, including defaults
- Save the transaction, or rollback if either of the previous two checks failed.

## Update

WIP

- Check the user has permission to update at least one field on objects of the given type
- Check the user has permission to update all the supplied fields on objects of the given type
- Get the object to be updated
- Check the user has permission to update at least one field on the object
- Check the user has permission to update all the fields on the object
- Tentatively update the object via a transaction
- Check the user has permission to update at least one field on the object
- Check the user has permission to update all the fields on the object
- Save the transaction, or rollback if either of the previous two checks failed.

## Delete

WIP

- Check the user has permission to delete objects of the given type*
- Get the object to be deleted
- Check the user has permission to delete the object
- Delete the object

*NOTE: Field-based permissions do not make sense in the context of record deletion. There should be constraints (either in code or the database itself) to specifically prevent field restrictions from being set on delete rules.
