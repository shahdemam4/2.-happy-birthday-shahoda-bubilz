HAPPY BIRTHDAY SHAHODA BUBILZ ♡

WHAT'S INCLUDED
- index.html: the birthday website
- assets/: your three original images (unchanged) and the original MP4 video
- config.js: Supabase connection settings (fill these before real publishing)
- supabase/setup.sql: database and security rules

OPEN A LOCAL PREVIEW
1. Extract this ZIP.
2. Open the folder in VS Code.
3. Double-click OPEN-WEBSITE.bat (Windows), or double-click index.html / open it with Chrome.
4. The design works in preview mode. The form will NOT collect shared/public letters until Supabase is connected.

IMPORTANT: REAL SHARED MAILBOX
This preview is not a live shared mailbox yet. To receive messages from other people's devices and keep them private until January 5, 2027, connect Supabase:
1. Create a Supabase project at https://supabase.com/ (use an account that you're allowed to create; a parent/guardian can help if needed).
2. In the Supabase project, open SQL Editor, paste all of supabase/setup.sql, and run it.
3. Open Authentication > Users and create the private owner account (use your own email; do not share the password).
4. Copy that user's UUID from Authentication > Users.
5. In SQL Editor run: insert into public.birthday_owners (user_id) values ('PASTE-OWNER-UUID-HERE');
6. Open Project Settings > API. Copy the Project URL and anon/public key into config.js. Do NOT use the service_role key.
7. Host the folder on a static host. GitHub Pages can host the front-end; Supabase stores the letters. Upload the whole folder, including assets and config.js.
8. To open the private dashboard, visit your site URL with #owner at the end, for example https://YOUR-SITE/#owner, then sign in.

SECURITY
- Public visitors can insert letters but cannot read them.
- The database only permits the owner account to read letters on/after 2027-01-05 (database-side rule, not just hidden UI).
- Keep config.js's anon key public as designed; never put a service_role key in the website.
- The design controls are saved in the current browser only. They do not change the original image/video files.

If you want to test the real message flow before January 5, do not weaken the date rule. The mailbox intentionally stays unreadable until the reveal date.
