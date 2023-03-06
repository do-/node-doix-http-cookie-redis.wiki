`node-doix-http-cookie-redis` is a plug in for the [`doix`](https://github.com/do-/node-doix) framework providing an HTTP cookie based session mechanism using [Redis](https://redis.io) for state storage.

# Installing
```
npm install doix-http-cookie-redis
```
# Usage
In your [WebService](https://github.com/do-/node-doix-http/wiki/WebService) descendant:

```js
const {WebService} = require ('doix-http')
const {CookieRedis} = require ('doix-http-cookie-redis')

module.exports = class extends WebService {
  constructor (app, o) {
    super (/*...*/)
    new CookieRedis ({/*...options...*/}).plugInto (this)
  }
}
```

# Options
| Name | Default | Description | Note
| ---- | -- | -- | -- |
| `name` | `'sid'` | name of the cookie |
| `ttl` | 60 | time to live, in minutes | affects the Redis [set](https://redis.io/commands/set/) command's `EX` option
| `prefix` | `''` | prepended to the session ID to form the key for Redis cache |