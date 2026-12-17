# Social App Backend

TypeScript backend for a social media platform supporting REST, GraphQL, and real-time chat/notifications.

![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-5-DC382D?style=flat-square&logo=redis&logoColor=white)
![GraphQL](https://img.shields.io/badge/GraphQL-16-E10098?style=flat-square&logo=graphql&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-4-010101?style=flat-square&logo=socketdotio&logoColor=white)

## Features

- Auth with access/refresh JWTs, OTP email verification, and Google OAuth
- Posts, comments, user profiles, and GraphQL endpoint (`graphql-http`)
- Real-time messaging and notifications via Socket.IO & Firebase Admin
- AWS S3 presigned/multipart file uploads and Redis caching

## Structure

```text
src/
├── common/            # Email, S3Bucket, security (JWT/OTP/hash/encrypt), multer, exceptions
├── config/            # Environment configuration service
├── DB/                # Mongoose models, repositories, and Redis client
├── Middlewares/       # Auth, validation, error middlewares
├── modules/           # auth, user, post, comment, chat, gql, realtime
├── app.bootstrap.ts   # Express & Socket.IO app bootstrap
└── main.ts            # Entry point
```

## Setup

```bash
npm install
cp .env.example .env
npm run dev
```

See `.env.example` for `PORT`, `DB_URI_*`, `REDIS_URL`, `TOKEN_SIGNATURE_*`, `GOOGLE_CLIENT_ID`, and `EMAIL_*`.
