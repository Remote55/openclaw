<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/readme/hero-still.webp">
  <img src="docs/readme/hero.webp" width="100%" alt="OpenClaw ตึกโรงแรมยามค่ำที่หน้าต่างเปิดปิดไฟทีละห้อง">
</picture>

# OpenClaw

OpenClaw is a hotel search for four cities: Tokyo, Bangkok, Paris and Hat Yai. Pick a city, dates and number of guests, and it returns rooms that are actually available, in Thai or English.

The idea is to grow it into one place where you can find a hotel and see what is on in town during your stay. The search half works today.

เว็บค้นหาโรงแรมที่ว่างในโตเกียว กรุงเทพฯ ปารีส และหาดใหญ่ ใช้ได้ทั้งภาษาไทยและอังกฤษ เป้าหมายคือค้นหาที่พักพร้อมดูว่าช่วงนั้นในเมืองมีงานอะไร ตอนนี้ส่วนค้นหาที่พักใช้งานได้แล้ว

## Where it stands

| Feature                                              | Status               |
| ---------------------------------------------------- | -------------------- |
| Hotel search with live rates from LiteAPI (sandbox)  | Works                |
| Thai and English interface                           | Works                |
| Search results cached for 5 minutes in Upstash Redis | Works                |
| Events, bookings and chat                            | Database tables only |
| Map, payments, AI assistant                          | Planned              |

## Run it

You need Node.js, pnpm, a [Supabase](https://supabase.com) project, a [LiteAPI](https://www.liteapi.travel) sandbox key and an [Upstash](https://upstash.com) Redis database.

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

## Inside

Built with Next.js 16, TypeScript, Tailwind CSS 4, shadcn/ui, Supabase and next-intl.

```text
src/app/[locale]/          pages, one set for both languages
src/app/actions/           server action behind the search form
src/lib/services/liteapi/  LiteAPI client, with responses checked by Zod
src/lib/services/hotels/   search logic and caching
messages/                  Thai and English text
supabase/                  schema and seed data
```

Run `pnpm typecheck` and `pnpm lint` before opening a pull request.

## Team

ซาน works on the frontend and UX, โมท on the backend and API, and เหม่ย on AI and data.

## License

[MIT](LICENSE)
