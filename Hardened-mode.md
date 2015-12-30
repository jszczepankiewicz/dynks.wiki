## Motivation
As dynks is itself piece of software that depends on third-party persistence layer (currently Redis) it may happen that some errors may occur. Example problems are:

1. Redis connection misconfiguration
2. Redis at specified location / port is down
3. Some errors during normal operation (read / write) to redis

The idea of hardenedMode is to degrate perfomance of responses from the application being cached as the cache will be disabled without showing errors from dynks persistence layer. This means that every request that may be cached will not be cached if error occurs. Problem is reported to logs as warning but the response from cached application is as if it was generated directly from the application without going through dynks cache layer.

## Configuration
By default hardenedMode is enabled which means you may find little bit harder to debug instability of your redis infrastructure than with hardenedMode disabled. If you are in the middle of some integration testing work it may be usefull to disable hardened mode to see stacktraces and errors in the responses from the application being cached.

## How it is implemented
Every method of `dynks.cache.CacheRepository` that may face exceptions from persistence layer is catching any runtime exception and transform to checked CacheRepositoryException. This exception is then catched in dynks caching filter which will just proxy the generated content to underlying filter chain and thus application itself.