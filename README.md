# Yagud Schedule Manager

Static weekly schedule manager for Yagud live operations.

## Shared Live Room Accounts

The `Yagud USA` room is the shared physical studio for `YagudSport` and `Yagud_ES`.
Use the **Live account** brush and the `ACCOUNT` column to assign the account for each
30-minute slot. Existing room schedules without an explicit account remain compatible
and are treated as `YagudSport`.

The previous standalone `Yagud_ES` room is retained for history and appears only when
the selected week contains legacy schedule data. Staff View, employee viewer pages,
Lark schedule replies, and schedule-change notifications include the selected account.

## Online Database

This page is prepared for Supabase storage. Create a table with:

```sql
create table if not exists public.schedules (
  id text primary key,
  payload jsonb not null,
  updated_at timestamptz not null default now()
);
```

Then fill these values near the top of `index.html`:

```js
const ONLINE_DB={
  provider:'supabase',
  url:'https://YOUR_PROJECT.supabase.co',
  anonKey:'YOUR_SUPABASE_ANON_KEY',
  table:'schedules',
  id:'main'
};
```

Until those values are configured, the app keeps a local browser cache as a fallback.

## Lark Integration

Phase 2 backend scaffolding is in:

- `supabase/functions/lark-bot`: Lark message callback for personal schedule lookup.
- `supabase/functions/lark-reminder`: weekly availability reminder sender.
- `supabase/functions/availability-submit`: availability submission endpoint that replaces the employee's prior submission for the same week.
- `supabase/functions/availability-report`: availability summary API.
- `supabase/migrations/202606300001_lark_integration.sql`: Lark user mapping tables.
- `docs/LARK_SETUP.md`: setup steps and required secrets.
