NestJS comes bundled with Passport.js for authentication and we use [`express-session`](https://www.npmjs.com/package/express-session) with a Redis session store via [`connect-redis`](https://www.npmjs.com/package/connect-redis) for session storage. Passport.js can be quite bemusing, as it abstracts away all authentication steps for any method of authentication. Passport.js is designed for RESTful applications in mind, however with a few tweaks we are able to make it work with GraphQL. You may wish to start by reading the [Authentication](https://docs.nestjs.com/security/authentication) documentation for NestJS.

In short, Passport is built on "strategies". A strategy is one method of logging in. For example, you can login "locally" via username and password, or you can login via OAuth with Discord. The implementation of Passport.js in NestJS applications comes in two parts:

1. Defining different authentication strategies for Passport.js.
2. Telling NestJS when to use those strategies via Guards.

> ℹ️ All classes which you create while following this article are automatically detected and registered with NestJS's Passport implementation, so long as you register them as a provider within the AuthModule.

# Strategy Definition

The NestJS Passport integration comes with a method `PassportStrategy` which takes in the Passport.js strategy that you're implementing and returns an extendable class. 

> ℹ️ Passport strategies can be downloaded from NPM. Glimpse currently uses [`passport-local`](https://www.npmjs.com/package/passport-local) and [`passport-discord`](https://www.npmjs.com/package/passport-discord). More strategies are available on the [Passport.js website](https://www.passportjs.org/packages/)

For each strategy of authentication, you will have a class that extends the return result of `PassportStrategy`. Each strategy should implement the `validate` method that is responsible for verifying that correct credentials were provided, and if so, returning the corresponding user. If validation fails, you will want to interrupt the request in some way, such as throwing an error or redirecting the user to another location. Strategy options can be passed via `super()` in the constructor. Here is an example of a simple local login strategy.

```ts
import { Strategy } from "passport-local";
import { PassportStrategy } from "@nestjs/passport";
// ...

@Injectable()
export class LocalStrategy extends PassportStrategy(Strategy) {
    constructor(private authService: AuthService) {
        super({ passReqToCallback: true }); // Pass the Express Request as the first parameter to `validate`
    }

    async validate(req: Request, username: string, password: string): Promise<User> {
        const user = await this.authService.attemptLogin(req, username, password);
        if (!user) {
            throw new UnauthorizedException();
        }
        return user;
    }
}
```

## User Serialization

When our strategies return a User, Passport does not know how to store that user object in the user's session so it persists across multiple requests. We need to inform it how to do so by creating a class that extends `PassportSerializer`. Your class should implement the `serializeUser` and `deserializeUser` methods. This class functions the same as normal Passport.js serialization, just [wrapped in a class](https://github.com/nestjs/passport/blob/b526fc965a6f8002ace357872335ffa7a00c9082/lib/passport/passport.serializer.ts). In Glimpse, we serialize a user as just their user ID, and then re-fetch the user with the corresponding ID during deserialization. You can read more about serialization in the [Passport documentation](https://www.passportjs.org/concepts/authentication/sessions/).

# Strategy Usage

The NestJS Passport integration comes with a built-in Guard `AuthGuard`. For each strategy of authentication, you will have a class that extends the return result of `AuthGuard`, which takes the name of the strategy as it's only argument (e.g. `local`, `discord`). The Guard's `canActivate` implementation will then call on Passport.js to initiate authentication. Thus, routes/resolvers annotated with this Guard will prompt Passport to attempt to authenticate you with the passed authentication strategy.

> ℹ️ Passport strategy names are predefined within the strategy, but can be overridden by passing your desired strategy name as a second argument to `PassportStrategy`

Here is a brief example of a simple local username/password login AuthGuard:

```ts
@Injectable()
export class GraphqlLocalAuthGuard extends AuthGuard("local") {
    async canActivate(context: ExecutionContext): Promise<boolean> {
        const request = getRequest(context); // Get the Express Request object
        const result = (await super.canActivate(context)) as boolean;
        // Tell the Passport AuthGuard to attempt to log the user in. This will call the strategy's validate method.
        await super.logIn(request);
        return result;
    }
}
```

This Guard can then be used by simply annotating the login endpoint/resolver with: `@UseGuards(GraphqlLocalAuthGuard)`.