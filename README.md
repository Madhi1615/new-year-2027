# A little secret from Madhi
Mobile-first, dependency-free New Year puzzle. Four chapters lead to a festive greeting, followed by a completely optional private note.

## Hosting
GitHub Pages serves index.html from main / (root). No build or external frontend dependency.

## Private notes
Responses are stored in the separate Supabase table public.new_year_2027_wishes. The public application can insert only consented notes and has no read, update or delete privileges. The owner manages responses, follow-up status and notes using the authenticated Supabase dashboard. No service-role key is included. The form does not ask for sensitive information. Do not copy private notes into this public repository.
