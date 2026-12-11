# FitPlan 2.0 – PWA with two separate accounts

This build includes email/password authentication and user-scoped workout storage using Supabase.

## Setup
1. Create a Supabase project.
2. In SQL Editor, run `supabase-schema.sql`.
3. In Project Settings → API, copy Project URL and the `anon`/publishable key.
4. Put them into `app-config.js` as `supabaseUrl` and `supabaseAnonKey`.
5. Upload all files in this folder to the root of your GitHub `fitplan` repository.
6. Enable GitHub Pages from Settings → Pages → Deploy from branch `main`, folder `/root`.

## Accounts
- Create the first account using the app's “Ustvari prvi račun” button.
- For the second account, the project owner adds a user in Supabase Dashboard → Authentication → Users → Add user. Use the other user's email and a temporary password, then give that password to them securely. They can sign in from their own phone.
- Do not put the Supabase `service_role` secret in this frontend. Never share passwords in chat.

## Security
The SQL enables Row Level Security and restricts every workout row to its owner (`auth.uid()`). The frontend only uses the public anon key. Keep Supabase email confirmation settings appropriate for your use.
