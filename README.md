# HostelMate 🏠

A simple, frontend-only expense tracker for hostel students. Built with
plain **HTML, CSS, and JavaScript** — no backend, no database, no build
tools. Data is stored in the browser's **localStorage**.

## Project structure

```
hostelmate/
├── index.html          # Login page
├── app.html             # Main app (dashboard, expenses, budget, etc.)
├── css/
│   └── style.css        # All styling (blue-based design system)
├── js/
│   ├── data.js           # Categories + a few demo accounts + sample data
│   ├── storage.js        # localStorage read/write helpers + user registry (sign up/login)
│   ├── auth.js            # Login + Sign Up page logic
│   └── app.js              # Main app logic (all views, CRUD, charts)
└── README.md
```

## How to run it (VS Code)

You do **not** need Node, npm, or any build step — this is plain
HTML/CSS/JS that runs directly in a browser.

1. Open the `hostelmate` folder in VS Code (`File → Open Folder…`).
2. Install the **Live Server** extension (by Ritwick Dey) from the
   Extensions panel if you don't already have it.
3. Right-click `index.html` in the file explorer → **"Open with Live Server"**.
4. Your browser opens automatically at something like
   `http://127.0.0.1:5500/index.html`.

Alternative (no extension): just double-click `index.html` to open it
directly in your browser (`file://...`). Everything works the same way,
since there's no server-side code — Live Server is just convenient for
auto-refresh while editing.

## Signing up / logging in

The login page now has two tabs:

- **Sign Up** — anyone can create their own account by entering their
  name, a username/password, hostel name, room number, an optional
  student ID (auto-generated if left blank), and their monthly budget.
  That account is saved to `localStorage` (in a `hostelmate_users`
  registry), so it's remembered the next time the same browser is used.
  A brand-new account starts with a clean slate — no expenses, no
  savings goal — using the budget you entered at sign-up.
- **Login** — sign back in any time with the username/password you
  registered with.

A few demo accounts are also seeded in automatically the first time the
app runs, so there's something to look at right away without signing up:

| Username  | Password |
|-----------|----------|
| student01 | pass01   |
| student02 | pass02   |
| student03 | pass03   |
| student04 | pass04   |
| student05 | pass05   |

Demo accounts come pre-loaded with sample expenses and a savings goal
(generated the first time that account logs in, dated within the
current month so the dashboard always has something to show). Every
account's data — demo or newly signed-up — is stored separately in
localStorage, so logging in as a different student shows completely
different data.

Once signed in, the **Profile** page lets you edit and re-save your
name, hostel, room number, and student ID at any time — updates are
written straight back into the `hostelmate_users` registry.

**To reset everything** (e.g. to re-demo from scratch): open DevTools →
Application → Local Storage → your site → delete the `hostelmate_users`
key and any `hostelmate_data_*` keys, then refresh.

## What each page does

- **Dashboard** – welcome message, this month's spending/savings/remaining
  balance/budget as colorful cards, an auto-generated performance summary,
  and two charts (spending by category, spending by day).
- **Expenses** – add/edit/delete expenses (amount, category, date, notes)
  in a table.
- **Budget** – set your monthly budget; the app calculates total spent,
  remaining, savings, and % used with a progress bar.
- **Savings Goal** – set one goal (name, target, current savings) with a
  progress bar.
- **Reports** – total expenses, total savings, highest spending category,
  remaining budget.
- **Profile** – edit and save your student name, hostel, room number,
  and student ID (budget is edited on the Budget page).

## How the "backend" works (it doesn't — and that's the point)

- `js/data.js` holds the expense categories, a handful of demo accounts
  (used only to seed the registry on first run), and a function that
  generates sample expenses/goals for demo accounts the *first* time
  they log in.
- `js/storage.js` is the only place that touches `localStorage`. It
  keeps a `hostelmate_users` registry (every signed-up account —
  username, password, name, hostel, room, student ID, budget) plus one
  data key per student like `hostelmate_data_student01` for their
  expenses/budget/goal. The currently logged-in user is remembered
  under `hostelmate_currentUser`.
- `auth.js` handles both the Login and Sign Up forms — sign-up writes a
  new account into the registry via `registerUser()`; login checks
  credentials via `verifyLogin()`.
- `app.js` reads the logged-in user via `findUserByUsername()`, and the
  Profile page writes edits back via `updateUser()`.
- Everything flows through those functions in `storage.js` and
  re-renders the DOM — there's no framework and no build step, which
  keeps it easy to explain in a viva.

## What I'd extend first

If you want to take this further, roughly in order of impact:

1. **Date-range filtering on Expenses/Reports** — right now "this month"
   is hardcoded to the calendar month; a simple dropdown (This Week /
   This Month / All Time) would make Reports much more useful.
2. **Multiple savings goals** instead of just one, with a small list/grid
   view instead of a single form.
2. **Recurring expenses** (e.g. auto-add a monthly mess bill) so students
   don't have to manually re-enter fixed costs.
3. **Export/print report** — a simple `window.print()`-friendly report
   view, or a CSV export button (no library needed, can build the CSV
   string manually).
4. **Form validation polish** — e.g. block future dates, cap notes length,
   show inline field errors instead of relying on the browser's default
   `required` validation.
5. **A real backend** — if this ever needs to work across devices, swap
   `js/storage.js` for calls to a small REST API (e.g. Node/Express +
   SQLite) while keeping the rest of the app almost untouched, since all
   data access already flows through that one file.

## Notes

- Chart.js is loaded from a CDN (`app.html`) — you'll need an internet
  connection for the charts to render (everything else works fully
  offline).
- Sign-up/login is fully client-side: passwords are stored in plain
  text in `localStorage` with no hashing and no server validation. This
  is intentionally a frontend-only teaching project, not something to
  use with real financial data or real passwords.
