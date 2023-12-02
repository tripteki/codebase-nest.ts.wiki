# Nest.ts Codebase

***

### Installation

1. **Project**

- Standard :<br />
`nest new` `{service}` `-p` `(npm,pnpm,yarn)` `-l` `(JavaScript, TypeScript)` `-g`

- Monorepo :<br />
`nest new` `{service}` `-p` `(npm,pnpm,yarn)` `-l` `(JavaScript, TypeScript)` `-g`<br />
`&&`<br />
`cd` `{service}` `&& nest generate app` `{sub_service}`

2. **Convention**

`curl -sL https://raw.githubusercontent.com/tripteki/convention/1.0.0/bin/apply | sh`

https://www.npmjs.com/package/@tripteki/eslint-config<br />
https://www.npmjs.com/package/@tripteki/prettier-config

***

### Configuration

**Performance**

* [Framework](https://docs.nestjs.com/techniques/performance)
* [Scale](https://dev.to/danudenny/clustering-nest-js-2mj7)
* Event-Listener ([Sync → Async](https://docs.nestjs.com/techniques/events), [Queue](https://docs.nestjs.com/techniques/queues))<br />
ServerSentEvent (1 way (_online_))<br />
PushNotification (1 way (_offline_))<br />
WebSocket/SocketIO (2 ways (_text_))<br />
WebRTC (2 ways (_binary_))<br />
* [Monolith → Micro Services](https://docs.nestjs.com/microservices/basics)

**Security**

* [Crypt & Hash](https://docs.nestjs.com/techniques/serialization), [Crypt & Hash](https://docs.nestjs.com/security/encryption-and-hashing)
* [Net](https://docs.nestjs.com/security/helmet), [Net](https://docs.nestjs.com/security/cors)

**Usable**

***(Mandatory)***

* [Version](https://docs.nestjs.com/techniques/versioning)
* [RESTful API Pagination](https://www.npmjs.com/package/nestjs-paginate), [GraphQL](https://docs.nestjs.com/graphql/quick-start)
* [Validation](https://docs.nestjs.com/techniques/validation)
* [Ratelimit](https://docs.nestjs.com/security/rate-limiting)
* [Authentication (Auth, OAuth, SSO)](https://docs.nestjs.com/security/authentication)
* [Authorization](https://docs.nestjs.com/security/authorization)

***(Optional)***

[MVC](https://docs.nestjs.com/techniques/session), [MVC](https://docs.nestjs.com/techniques/mvc)

1. **Documentation**

https://docs.nestjs.com/recipes/documentation<br />
https://docs.nestjs.com/openapi/introduction

2. **Configuration**

https://docs.nestjs.com/techniques/configuration

3. **Cache**

https://docs.nestjs.com/techniques/caching

4. **Database**

https://docs.nestjs.com/techniques/database<br />
[https://docs.nestjs.com/recipes/prisma](https://stackoverflow.com/questions/69581717/where-is-the-best-place-to-put-prisma-middleware-on-nestjs)<br />
[https://docs.nestjs.com/recipes/sql-typeorm](https://github.com/tripteki/codebase-nest.ts/commit/34efc3cf99374b09596eb90a40194b43dd57e460)<br />
https://docs.nestjs.com/recipes/mongodb

5. **Locale**

https://www.npmjs.com/package/nestjs-i18n

6. **Log**

https://docs.nestjs.com/techniques/logger

7. **Monitor**

https://docs.nestjs.com/recipes/terminus

***

### Development

`nest g resource` `{service/sub_service}`

### Run

**Lint**<br />
`npm run lint`

**Test**<br />
`npm run test`

**Serve**<br />
`npm run build && npm run start`
