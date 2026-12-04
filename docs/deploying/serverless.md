# Deploying an addon to a Node.js serverless host

Use [getRouter](../README.md#getrouteraddoninterface) when your host runs an HTTP handler. It serves the addon protocol routes, including `/manifest.json`. The host listens for requests.

Export the interface from your addon module after defining its handlers. For example, if your addon is in `addon.js`, replace its `serveHTTP(...)` call with:

```javascript
module.exports = addon.getInterface()
```

Install Express as a dependency of your addon:

```sh
npm install express@4
```

Create `serverless.js` alongside `addon.js`:

```javascript
const express = require('express')
const { getRouter } = require('stremio-addon-sdk')
const addonInterface = require('./addon')

const app = express()
app.use(getRouter(addonInterface))

module.exports = app
```

Follow your host's instructions to use the exported app as the HTTP handler. Route addon requests to it with their original paths, including `/manifest.json` and any resource paths such as `/catalog/movie/example.json`.

After deploying, check that `https://your-addon.example/manifest.json` returns your manifest as JSON without requiring a hosting-provider sign-in. Use that HTTPS URL to install or [publish your addon](../README.md#publishtocentralurl).

For responses that can be shared across users, [request handlers](../api/requests) can return `cacheMaxAge` in seconds. The SDK sets a public `Cache-Control` header for those responses. Shared caching depends on your host's configuration.
