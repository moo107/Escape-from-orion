# Escape from Orion 🚀

A browser-based escape room game. Register your crew, share a 10-minute countdown and solve puzzles to escape the exploding spaceship **ECLIPS‑7** before time runs out.

![Room 1](docs/room1.png)

## Features
- Player registration and login with hashed passwords (`password_hash`)
- Teams and users stored in MySQL
- Shared 10-minute countdown that redirects to a game-over page when time runs out
- Puzzles loaded from the database (not hardcoded), with hints
- Image lightbox with clues per puzzle
- Automatic transition from room 1 to room 2
- Win page that saves the team's finish time
- Admin panel (role-based access):
  - full CRUD for puzzles
  - team management
  - score page

## Tech stack
PHP (PDO, sessions), MySQL, JavaScript, HTML/CSS

## Project structure
```
escape-from-orion/
├── config.php        # database settings
├── functions.php     # PDO connection + CRUD functions
├── index.php         # landing page
├── login.php / register.php / logout.php
├── win.php / verlies.php
├── admin/            # admin panel (riddles, teams, scores)
├── rooms/            # game rooms and progress saving
├── css/ js/ img/
└── sql/              # database schema
```

## Installation
1. Clone the repository
   ```bash
   git clone https://github.com/moo107/escape-from-orion.git
   ```
2. Start Apache and MySQL (for example with XAMPP)
3. Create a database called `escape-room` and import `sql/escape-room.sql` via phpMyAdmin
4. Check the settings in `config.php`
5. Open `http://localhost/escape-from-orion/`
6. To access the admin panel, set `role = 'admin'` for a user in the `users` table

## My contribution
(Write 2-3 lines about what YOU built, for example: room 1, login/registration, CRUD refactor, admin panel.)

## Screenshots
| Landing | Room 1 | Admin panel |
|---|---|---|
| ![](docs/landing.png) | ![](docs/room1.png) | ![](docs/admin.png) |

## What I learned
- Structuring a PHP application around reusable functions (CRUD)
- Sessions, authentication and role-based access
- Working with PDO and prepared statements
- Teamwork with Git on a shared codebase

## Known limitations
This is a school project. Known next steps:
- Validate puzzle answers on the server instead of in the browser
- Use POST (with CSRF protection) for delete actions
- Share the countdown across rooms and store progress for room 2

## Authors
Mohamed El Majaiti and classmates – MBO4 Software Developer, Rotterdam
