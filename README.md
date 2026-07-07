# bite-size-tale

## Securing Microservice

Monolith arch have one front door, one TLS cert and one auth.

Microservice will have many so to handle that we have two patterns

1.  **Anti-pattern**

    To have one service for authorization and all the request should go through this service for permission.
2.  **Pattern**

    The authorization is done in the resource service side, so that authorization does not have single point of failure.
