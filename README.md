# Wedding Invitation Backend

The REST API behind a digital wedding invitation: guest lists with RSVP codes, a photo gallery on S3, a gift registry, guest wishes with reactions, and visit analytics. Written in Kotlin with Ktor and PostgreSQL.

![Kotlin](https://img.shields.io/badge/Kotlin-1.9-7F52FF?logo=kotlin&logoColor=white)
![Ktor](https://img.shields.io/badge/Ktor-2.3-087CFA?logo=ktor&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14-4169E1?logo=postgresql&logoColor=white)
![Build](https://github.com/abdulmuhg/wedding-invitation-backend/actions/workflows/build.yaml/badge.svg)

## Features

- **Guests and RSVP:** add guests, look a guest up by their invitation code, and record RSVPs.
- **Photo gallery:** multipart photo upload to Amazon S3, grouped into albums and categories such as pre-wedding.
- **Gift registry:** create, update and remove gift items.
- **Wishes and reactions:** guests leave wishes and react to them, with a per-guest hourly rate limit on reactions.
- **Analytics:** record invitation events and read a per-wedding summary.

## API

Every route is scoped to one wedding: `/api/weddings/{weddingId}/...`

| Area | Method and path |
| --- | --- |
| Guests | `GET /guests` · `POST /guests` · `POST /guests/rsvp` · `GET /guests/{code}` |
| Photos | `POST /photos` (multipart) · `GET /photos/{category}` |
| Gallery albums | `GET /gallery/albums` · `POST /gallery/albums` · `PUT /gallery/albums/{albumId}` · `DELETE /gallery/albums/{albumId}` |
| Gifts | `GET /gifts` · `POST /gifts` · `PUT /gifts/{giftId}` · `DELETE /gifts/{giftId}` |
| Wishes | `GET /wishes` · `POST /wishes` · `POST /wishes/{wishId}/reactions` |
| Analytics | `POST /analytics/events` · `GET /analytics` |

## Architecture

```
routes/        Ktor routing, one file per area
repositories/  Database access with Exposed (DSL + DAO)
models/        Exposed tables and kotlinx.serialization DTOs
services/      S3Service for photo storage
utils/         Schema migration, rate limiter, test data
```

Tables are created on start-up with Exposed `SchemaUtils`. CI builds every push and pull request to `main` with GitHub Actions.

## Running locally

Requirements: JDK 17 and Docker.

```bash
# 1. Start PostgreSQL (local development only: the compose file uses a default password)
docker compose up -d db

# 2. Configure the app (defaults point at the local database)
export DATABASE_URL=jdbc:postgresql://localhost:5432/wedding_db
export DATABASE_USER=wedding_user
export DATABASE_PASSWORD=wedding_password
export AWS_ACCESS_KEY_ID=...        # only needed for photo upload
export AWS_SECRET_ACCESS_KEY=...
export AWS_REGION=...
export AWS_BUCKET_NAME=...

# 3. Run the server on http://localhost:8080
./gradlew run
```

## Tech stack

Kotlin 1.9 · Ktor 2.3 (Netty) · Exposed 0.45 · PostgreSQL 14 · AWS SDK for Kotlin (S3) · kotlinx.serialization · Logback · Docker Compose · GitHub Actions

## Status

Built in January 2025 and not actively maintained. There are no automated tests yet, and the compose file is meant for local development only.
