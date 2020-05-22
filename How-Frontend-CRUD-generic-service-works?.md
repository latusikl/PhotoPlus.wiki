What for?
=========

The reason is similar to usage of such a solution on backend side - avoid boilerplate.

There is created abstract class:
```typescript
export abstract class AbstractService<T>
```

This class should be extended and provided with type of Model. After that and providing:
 - Start endpoint name
 - HttpClient


Available operations:
 - GET All
 - GET Single
 - GET All from provided link (HATEOAS)
 - GET Single from provided link (HATEOAS)
 - POST
 - PATCH
 - DELETE
 - GET Page
 - GET Page count

