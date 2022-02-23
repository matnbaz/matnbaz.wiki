## Without Docker

### Requirements

- Node.js
- PostgreSQL
- Redis

### Setting up the project

1. Clone the repository
2. Copy `.env.example`, rename it to `.env` and fill it with your Postgres credentials
3. run `yarn` to install the packages
    - Check this [page](https://stackoverflow.com/questions/62111860/npm-i-puppeteer-has-failed-to-set-up-chromium-r756035) if you run into any issue downloading puppeteer. (Either use a VPN‌ or skip puppeteer)
4. OPTIONAL: run `yarn prisma db seed` for some dummy data

## With Docker

```TODO```

## Running The Server (API)

Make sure the Postgres and Redis are running, then run:
```
yarn start server
```
or you could do the shorter version:
```
yarn start
```
### GraphQL Playground

You can access the GraphQL playground via `http://localhost:3333/graphql`.

### Admin Panel

You can access the Adminjs panel via `http://localhost:3333/admin`.

## Running The Web Client (Next.js)

To start the Next.js development server, run:
``` 
yarn start web
```

### Connecting To Production Server

If you just wanna run the client and don't want to deal with the back-end, you could set the GraphQL endpoint to the production server by changing `NEXT_PUBLIC_GRAPHQL_ENDPOINT` in your .env to `https://matnbaz.net/graphql`. Just remember to restart the server after doing so.

## Running The Image Generator

The image generator is used to create images for our blog and social media. It uses puppeteer, so if you skipped installing puppeteer, you might wanna take care of that.

```
yarn start image-generator
```

