<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/logo-dark.svg">
    <img src="assets/brand/logo-light.svg" alt="Redis Cloud" width="379">
  </picture>
</p>

<p align="center"><b>Check what a Redis ACL user can do: connect, PING, SET, GET and DEL, with latency.</b></p>

<p align="center">
  <a href="https://redis-cloud.vercel.app"><img alt="live redis-cloud" src="https://img.shields.io/badge/live-redis--cloud-dc382d?style=flat-square&logo=vercel&logoColor=white"></a>
  <img alt="Node ESM" src="https://img.shields.io/badge/Node-ESM-339933?style=flat-square&logo=nodedotjs&logoColor=white">
  <img alt="Express 5" src="https://img.shields.io/badge/Express-5-000000?style=flat-square&logo=express&logoColor=white">
  <img alt="node-redis 5" src="https://img.shields.io/badge/node--redis-5-DC382D?style=flat-square&logo=redis&logoColor=white">
</p>

<p align="center">
  <a href="https://redis-cloud.vercel.app">Live</a> ·
  <a href="#what-it-checks">What it checks</a> ·
  <a href="#run-locally">Run locally</a> ·
  <a href="#deploy-to-vercel">Deploy to Vercel</a>
</p>

Point it at a Redis server with a username and password, press **Check**, and it tells you which commands that
ACL user is allowed to run, and how long each one took. Every test key is written under `redis-speed-test:` and deleted
afterwards when the user may delete.

## What it checks

| Test | Allowed means |
|---|---|
| Connection | the server accepts the host, port, TLS setting and credentials |
| `PING` | the user may run `PING` |
| `SET` / `GET` / `DEL` | the user may write, read and delete a key under `redis-speed-test:` |

Each result is **ALLOWED** or **FAILED** with the reason Redis gave (for example `NOPERM`), plus the latency in ms.
The page itself sits behind HTTP Basic auth; with no app credentials set, every request is refused.

## Run locally

```sh
npm install            # then create .env with the variables below
npm start              # http://localhost:3000
```

| Variable | What it is |
|---|---|
| `REDIS_HOST`, `REDIS_PORT` | Redis server |
| `REDIS_USERNAME`, `REDIS_PASSWORD` | the ACL user to test |
| `REDIS_TLS` | `true` for a TLS connection |
| `APP_USERNAME`, `APP_PASSWORD` | Basic auth login for this page |
| `PORT` | HTTP port, default `3000` |

## Deploy to Vercel

`vercel.json` routes every request to `api/index.js`, which serves the same Express app. Set the variables above in
the Vercel project settings and deploy.
