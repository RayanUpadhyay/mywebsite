# Visitor counter: setup

The simple view's footer and the room's door screen show how many people have visited ("1,234 visitors so far"). Each browser counts once (it remembers that in `ru-counted`). The count lives in the same Supabase project as the private chat, so no other service is involved.

Until the setup below is done, the requests fail and the counter stays hidden. Nothing else on the page is affected.

## One-time setup (about 2 minutes)
In the Supabase project (the one whose URL is in `CHAT_CFG`), open **SQL Editor** and run:

```sql
create table public.visits (
  id int primary key default 1 check (id = 1),
  n bigint not null default 0
);
insert into public.visits (id, n) values (1, 0);
alter table public.visits enable row level security;
create policy "read the count" on public.visits for select using (true);

create or replace function public.visit_hit() returns bigint
language sql security definer set search_path = public as $$
  update public.visits set n = n + 1 where id = 1 returning n;
$$;
revoke all on function public.visit_hit() from public;
grant execute on function public.visit_hit() to anon;
```

Visitors can only read the number or add one to it. They can't change it any other way, because there's no insert or update policy on the table and the function only ever adds 1.

To start the count from a different number, run `update public.visits set n = 500 where id = 1;`.

Like any public counter, someone could inflate it by calling the function in a loop. It's a rough count, not analytics.
