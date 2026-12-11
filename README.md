# Jadwal Shalat TV (Android TV / STB)
1. **Supabase** (gratis): buat project, jalankan SQL ini di SQL Editor:
```sql
create table config(id int primary key, data jsonb not null default '{}');
alter table config enable row level security;
create policy "baca" on config for select using (true);
create policy "tulis" on config for all to authenticated using (true) with check (true);
insert into config values (1,'{}');
```
   Authentication > Users > Add user (email+password admin). Matikan "Allow new signups".
2. Isi `app/src/main/assets/config.js` dengan Project URL & anon key.
3. Upload semua ke GitHub → tab **Actions** → unduh artifact `JadwalShalatTV-apk` → pasang di STB.
4. BO: buka `bo/admin.html` (aktifkan GitHub Pages, buka `https://USER.github.io/REPO/bo/admin.html`).
5. Autostart: buka aplikasi sekali; di Android 10+ beri izin "Display over other apps".
