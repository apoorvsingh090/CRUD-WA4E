# CRUD-WA4E — PHP resume-database CRUD (WA4E course, 2020)

Week-4 assignment from *JavaScript, jQuery, and JSON* (WA4E / Dr. Chuck):
extend a resume database with **Create/Read/Update/Delete** over three
tables — Profile, Position (many-to-one to Profile), and Education
(many-to-many Profile↔Institution) — with a jQuery autocomplete field for
the school name. The assignment spec lives in `course4-week4/README.md`.

## Layout

- `course4-week4/add.php`, `edit.php`, `view.php`, `delete.php` — CRUD pages
- `course4-week4/autos.php` — autocomplete endpoint for institution names
- `course4-week4/login.php` / `logout.php` — session login (course sample logic)
- `course4-week4/pdo.php` — PDO connection (**course-sample credentials
  `fred`/`zap` on a local `misc` DB — change them; never deploy as-is**)
- Bootstrap 3 + jQuery UI via CDN (2016-era pins, as per the course)

## Run (local, educational)

Needs a PHP + MySQL/MariaDB stack (e.g. XAMPP/WAMP): create the `misc`
database and the course schema, fix the credentials in `pdo.php`, then
serve `course4-week4/` with PHP's built-in server.

## Honest limitations

This is a 2020 course submission kept as a learning artifact: CDN pins are
old, passwords flow is the course sample, and there are no tests. Modern
successors in this account: [india-law-radar](https://github.com/apoorvsingh090/india-law-radar)
(Python/SQLite done to production standard).

MIT licensed (added at audit); course sample code follows WA4E terms.
