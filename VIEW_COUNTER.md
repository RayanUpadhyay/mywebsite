# View counter: setup

The site shows a visit count next to the name in the simple version, and on the room's entry screen. A visit is one browser on one day. Until the setup below is done, the count simply stays hidden.

It uses the same Supabase project as the private chat. Only the public anon key is in the page, and the anon key can't touch the table directly: it can only call the two functions below.

## One-time setup (about 2 minutes)

In the Supabase project, open **SQL Editor** and run:

```sql
create table public.site_counter (
  name text primary key,
  n bigint not null default 0
);
insert into public.site_counter (name, n) values ('views', 0);

-- row level security on, with no policies: nobody can read or write the table directly
alter table public.site_counter enable row level security;

-- add one visit and return the new total
create or replace function public.bump_views() returns bigint
language sql security definer set search_path = public as $$
  update public.site_counter set n = n + 1 where name = 'views' returning n;
$$;

-- just read the total
create or replace function public.get_views() returns bigint
language sql security definer set search_path = public stable as $$
  select n from public.site_counter where name = 'views';
$$;

revoke all on function public.bump_views() from public;
revoke all on function public.get_views() from public;
grant execute on function public.bump_views() to anon;
grant execute on function public.get_views() to anon;
```

That's it. The next visit to the site counts as 1.

## Things to know

- The count is honest but not tamper-proof: anyone who reads the page's code could call `bump_views` in a loop. For a personal site that's fine; if it ever matters, the count can be reset in the table.
- To start again from zero: `update public.site_counter set n = 0 where name = 'views';`
- To hide the count from the site without deleting anything, run `revoke execute on function public.bump_views() from anon; revoke execute on function public.get_views() from anon;` and it disappears from the page.
- Never put the `service_role` key in the site.
