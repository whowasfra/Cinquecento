# Cinquecento

Cinquecento is a web implementation of the traditional Italian card game of the same name, popular in southern Italy. It builds on Briscola and adds declarations that bring an extra strategic layer to play.

The project was created for a Web Design course. Players can compete against a computer opponent, track their game statistics, and compare their results on a leaderboard.

## Features

- Play Cinquecento against a computer opponent
- Register and sign in to a player account
- Track games played and won
- View the player leaderboard
- Play with declarations and the game's scoring rules
- Use a canvas-based game interface

## Technology

- **Frontend:** HTML5, CSS3, and JavaScript; HTML Canvas for game rendering
- **Backend:** PHP
- **Database:** MySQL
- **Local development:** XAMPP (Apache and MySQL)

## Project structure

```text
Cinquecento/
├── index.php                 # Redirects to the home page
├── db.sql                    # Database schema and initial data
├── css/                      # Stylesheets
├── html/                     # Home, game, login, profile, leaderboard, and rules pages
├── php/                      # Backend scripts and database/session configuration
├── scripts/                  # Card, player, game, and UI JavaScript
└── images/                   # Card and interface assets
```

## Data model

The `cinquecento_db` database stores player accounts in a `users` table, including usernames, password hashes, registration dates, and played/won game totals.

## Getting started

1. Clone the repository into your XAMPP `htdocs` directory.
2. Start Apache and MySQL from the XAMPP Control Panel.
3. Configure the local database connection in `php/db_config.php`.
4. Import `db.sql` using phpMyAdmin.
5. Open `http://localhost/Cinquecento` in your browser.

> **Warning:** `db.sql` begins by dropping and recreating `cinquecento_db`. Back up any existing data or edit the SQL file before importing if you need to preserve that database.

## Game rules

The goal is to be the first player to reach 500 points. The game uses a 40-card deck, with five cards dealt to each player.

**Card-taking order, strongest to weakest:** Ace, Three, King, Knight, Jack, Seven, Six, Five, Four, Two.

**Declarations:**

- A declaration requires the King and Knight of the same suit.
- The first declaration is worth 40 points and sets the trump suit.
- Each subsequent declaration is worth 20 points.
- A trump card can only be beaten by a card of the trump suit.

**Card points:**

| Card | Points |
| --- | ---: |
| Ace | 11 |
| Three | 10 |
| King | 4 |
| Knight | 3 |
| Jack | 2 |
| All other cards | 0 |

There are 120 card points in the deck.

## Security

The current implementation uses PHP's `password_hash()` and `password_verify()` for password hashing, prepared statements in the login and registration flow, and hardened PHP session settings. The checked-in `php/db_config.php` uses only the standard local XAMPP connection (`localhost`, `root`, and an empty password); these development defaults are not suitable for a public deployment. These safeguards do not by themselves make the application production-ready.

Before deploying publicly, the security roadmap includes moving database credentials out of source code, requiring HTTPS and secure session cookies, adding CSRF protection and consistent input/output validation, and enforcing game results and score updates on the server rather than trusting client-side state.

## Roadmap

The following items are planned; they are not features of the current release.

1. **Extract a deterministic game engine:** refactor the JavaScript rules into a deterministic, testable engine that can be shared by the client and server. Keep move validation and authoritative game state on the server to prevent clients from submitting invalid or manipulated results.
2. **Add real-time 1v1 multiplayer:** introduce a WebSocket server for synchronized turns, matchmaking, and private rooms. Node.js with Socket.IO or PHP with Ratchet are candidate approaches; the implementation will need to select one.
3. **Prepare for deployment and verify the rules:** containerize the application with Docker, including its PHP/Node.js services and MySQL database, and create an automated rules test suite with specific coverage for declarations. Use this foundation to prepare for an online deployment.
4. **Improve onboarding and usability:** add an interactive tutorial for the rules and declarations, and improve the mobile experience.

Production security work—including externalizing database credentials, HTTPS and secure session cookies, CSRF protection, and input/output validation—is also required before public deployment; see [Security](#security).

## Author

Francesco ([@whowasfra](https://github.com/whowasfra))

Created as a Web Design course project.
