# TON Radar Ready

## Install
```bash
npm i
npm run dev
```

## Deploy
- Vercel free tier
- Cloudflare Pages free tier

## Next
Replace mock data in lib/ton.ts with TON API calls.


## Vercel deploy

1. Create a new GitHub repo and push this folder.
2. In Vercel, import the repo.
3. Add environment variables:
   - TONAPI_KEY
   - TONAPI_BASE_URL (optional, default is https://tonapi.io/v2)
4. Deploy.

Locally, copy .env.example to .env.local and fill the key.
