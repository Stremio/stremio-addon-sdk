# Deploying an addon to Fly.io

Start with a working Node.js addon that uses the Stremio Addon SDK. You'll need a `package-lock.json`, an `npm start` script that runs your addon, and the [Fly.io CLI](https://fly.io/docs/flyctl/install/). Check [Fly.io pricing](https://fly.io/pricing/) before deploying.

## Prepare your addon

Set the port in your existing `serveHTTP` call. It needs to match the Fly application's internal port.

```javascript
serveHTTP(builder.getInterface(), { port: Number(process.env.PORT || 8080) })
```

Add a `Dockerfile` in the directory with `package.json`:

```dockerfile
FROM node:24-slim
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev
COPY . .
ENV PORT=8080
EXPOSE 8080
CMD ["npm", "start"]
```

Add a `.dockerignore` to keep local dependencies, Git metadata, and environment files out of the image:

```text
node_modules
.git
.env
.env.*
```

## Deploy

From the addon directory, create the Fly application and generate `fly.toml`:

```sh
fly launch --no-deploy
```

In the generated file, set the following values in the existing `[http_service]` section:

```toml
[http_service]
  internal_port = 8080
  force_https = true
```

If your addon needs credentials, set them using [Fly secrets](https://fly.io/docs/apps/secrets/). Then deploy:

```sh
fly deploy
```

Open `https://<your-app-name>.fly.dev/manifest.json` to check that it returns your manifest as JSON without a sign-in prompt. Use that URL to [install your addon](../testing.md#how-to-install-addon-in-stremio).
