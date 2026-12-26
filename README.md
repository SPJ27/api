# API

This is a personal api service that I am building to build reusable APIs. It only has a few APIs for now, but I am working on some other integrations.

## Stack

- Next.js
- Tailwind
- Better Auth

## Authentication

generate the key at [api.sakshamjain.dev](https://api.sakshamjain.dev).
send the key in the `x-api-key` header on every request:

## Endpoints

`GET /api/hackatime/stats`

returns all time hackatime stats

**Headers**

 - x-api-key: put in your api key

**Response** (languages list shortened)

```json
{
  "data": {
    "username": "spj",
    "user_id": "24056",
    "is_coding_activity_visible": true,
    "is_other_usage_visible": true,
    "status": "ok",
    "start": "2016-10-09T15:52:42Z",
    "end": "2026-10-09T23:59:59Z",
    "range": "all_time",
    "human_readable_range": "All Time",
    "total_seconds": 983821,
    "daily_average": 269,
    "human_readable_total": "273h 17m 1s",
    "human_readable_daily_average": "4m 29s",
    "languages": [
      {
        "name": "TypeScript",
        "total_seconds": 260354,
        "text": "72h 19m",
        "hours": 72,
        "minutes": 19,
        "percent": 26.46,
        "digital": "72:19:14",
        "color": "#3178c6"
      }
    ],
    "streak": 3
  },
  "trust_factor": {
    "trust_level": "blue",
    "trust_value": 0
  }
}
```

## How to run locally

1. ```bash
 git clone https://github.com/SPJ27/api
 ```
2. ```bash
cd ./api
```
3. ```bash
npm i
```
4. ```
npm run dev
```

your app is started at [localhost](http://localhost:3000)

## More featurs

 [ ] Getting all of my repo stats
 [ ] Uploading to hack club cdn
 [ ] AI models
 [ ] Adding Public and Private endpoints
