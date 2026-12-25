# Shretech Digital website

The company website, with services, a blog, a contact form and a chatbot dashboard.

## Built with

Next.js 13, React, TypeScript and Tailwind CSS. Contact form messages are saved in Supabase.

## Run it on your computer

1. Install the packages:

   ```bash
   npm install
   ```

2. Create a file named `.env.local`. The contact form needs `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY`. The service role key is secret, so never commit it.
3. In Supabase, run `database/setup-contact-table.sql` once to create the contact table.
4. Start it and open http://localhost:3000:

   ```bash
   npm run dev
   ```

## Where things are

| Folder | What it holds |
| --- | --- |
| `src/app/` | The pages |
| `src/app/blog/` | One folder per blog article |
| `src/app/api/` | Contact form and dashboard code |
| `database/` | Database setup |
