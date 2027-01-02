<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/readme/hero-still.webp">
  <img src="docs/readme/hero.webp" width="100%" alt="OpenClaw ตึกโรงแรมยามค่ำที่หน้าต่างเปิดปิดไฟทีละห้อง">
</picture>

# OpenClaw

Hotel search for Tokyo, Bangkok, Paris and Hat Yai, in Thai and English. Pick a city, dates and how many adults, and it lists up to 20 hotels with the cheapest rate for each in USD. Rates come from LiteAPI's sandbox, so you can't book anything yet.

We want it to also show what's on in town while you're there. That part is only database tables for now, and so are bookings and chat. The map, payments and the AI assistant aren't started.

เว็บหาโรงแรมในโตเกียว กรุงเทพฯ ปารีส และหาดใหญ่ ใช้ได้ทั้งไทยและอังกฤษ อยากให้หาที่พักแล้วเห็นด้วยว่าช่วงนั้นในเมืองมีงานอะไร ตอนนี้เสร็จแค่ส่วนค้นหา

## Run it

You need Node.js, pnpm, a [Supabase](https://supabase.com) project and a [LiteAPI](https://www.liteapi.travel) sandbox key. An [Upstash](https://upstash.com) Redis database is optional. With one, search results are cached for 5 minutes.

```bash
git clone https://github.com/Remote55/openclaw.git
cd openclaw
pnpm install
cp .env.example .env.local
```

Fill in `.env.local`, then apply `supabase/migrations` and `supabase/seed.sql` to your Supabase project. The seed adds the four cities.

```bash
pnpm dev
```

Open http://localhost:3000.

## Code layout

```text
src/app/[locale]/          pages, one set for both languages
src/app/actions/           server action behind the search form
src/lib/services/liteapi/  LiteAPI client, with responses checked by Zod
src/lib/services/hotels/   search logic and caching
messages/                  Thai and English text
supabase/                  schema and seed data
```

It's Next.js 16 with TypeScript, Tailwind CSS 4, shadcn/ui and next-intl. Run `pnpm typecheck` and `pnpm lint` before opening a pull request.

## Team

ซาน works on the frontend and UX, โมท on the backend and API, and เหม่ย on AI and data.

## License

[MIT](LICENSE)
