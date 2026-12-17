# Social App Backend

TypeScript Express 5 backend for a social media platform combining REST endpoints, a `/graphql` endpoint, Socket.IO real-time messaging/presence, Redis caching, and AWS S3 media storage.

![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-5-DC382D?style=flat-square&logo=redis&logoColor=white)
![GraphQL](https://img.shields.io/badge/GraphQL-16-E10098?style=flat-square&logo=graphql&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-4-010101?style=flat-square&logo=socketdotio&logoColor=white)

## Architecture

- **Entry & Bootstrap (`src/main.ts` -> `src/app.bootstrap.ts`)**:
  - Connects to MongoDB (`testDBConnection`) and Redis (`testRedisConnection`) before binding Express.
  - Mounts REST routers (`/auth`, `/user`, `/post`, `/chat`, `/comment`) plus an authenticated `/graphql` handler (`graphql-http`) injecting `{ user, tokenPayload }` into GraphQL context.
  - Attaches `realtimeGateway.initializeIO(server)` to the HTTP server for Socket.IO with socket-level `authentication` middleware.
  - All unmatched routes hit `/*dummy` (404 JSON) followed by `globalErrHandlingMiddleware`.
- **Auth & Security (`src/common/security/`, `src/Middlewares/`)**:
  - Dual-role JWT access & refresh signatures (`User` and `Admin`), bcrypt password hashing, CryptoJS field encryption (`ENCRYPTION_KEY`), OTP generation/verification, and Google OAuth (`google-auth-library`).
  - Zod request & realtime payload validation (`validation`, `validationRealtime`).
- **Media (`src/common/S3Bucket/s3bucket.service.ts`)**:
  - `GET /uploads/*path` streams objects directly from S3 (supports `?download=true&filename=...`).
  - `GET /pre-signed-upload/*path` returns presigned S3 URLs.

## Domain Models & API Surface

- **Mongoose Models (`src/DB/Models/`)**: `User`, `Post`, `Comment`, `Chat` (backed by repository wrappers in `src/DB/Repo/`).
- **Auth (`/auth`)**: `POST /signup`, `POST /login`, `POST /signup/gmail`, `POST /verify-email`, `POST /verify-email-resendOtp`, `POST /forget-password`, `POST /forget-password-resend`, `POST /verify-forget-password`
- **User (`/user`)**: `GET /`, `DELETE /`, `POST /logout`, `POST /upload-profile-pic`, `DELETE /profilePic`, `POST /upload-cover-pics`, `PATCH /coverPics`, nested `/:userId/chat`
- **Post (`/post`)**: `GET /`, `POST /`, `PATCH /:postId`, `DELETE /:postId`, `POST /react/:postId`
- **Comment (`/comment`)**: `POST /:postId`, `POST /:postId/reply/:commentId`, `GET /details/:commentId`, `PATCH /:commentId`, `DELETE /:commentId`, `POST /react/:commentId`
- **Chat (`/chat` & `/user/:userId/chat`)**: `GET /`, `POST /create-group`, `GET /group/:groupId`
- **GraphQL (`/graphql`)**: Authenticated queries/mutations composed from `src/modules/user/gql/` and `src/modules/post/gql/`.

## Structure

```text
src/
├── common/
│   ├── email/         # Nodemailer config & templates
│   ├── enums/         # chat, multer, otp, post, security, user enums
│   ├── exceptions/    # Custom & domain exception classes
│   ├── multer/        # Upload & MIME validation
│   ├── Notification/  # Firebase Admin push notifications
│   ├── S3Bucket/      # AWS S3 upload/stream/presign service
│   └── security/      # Hash, encrypt, OTP, JWT token service
├── config/            # config.service.ts
├── DB/                # Mongoose connection, Models, Repo, Redis client
├── Middlewares/       # authentication, validation, globalErr
├── modules/           # auth, user, post, comment, chat, gql, realtime
├── app.bootstrap.ts   # Express, GraphQL & Socket.IO setup
└── main.ts            # Process entry point
```

## Environment & Run

```bash
npm install
cp .env.example .env
npm run dev            # Runs tsc --watch concurrently with node --watch ./dist/main.js
```

Note: `npm run dev` compiles TypeScript to `dist/` and watches `./dist/main.js` — ensure `PORT`, `DB_URI_ATLAS` / `DB_URI_LOCAL`, `REDIS_URL`, `TOKEN_SIGNATURE_*`, `ENCRYPTION_KEY`, `GOOGLE_CLIENT_ID`, and `EMAIL_*` are set in `.env`.
