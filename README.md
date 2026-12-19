# AgileCards (Ruby on Rails)

Lightweight Rails 8 prototype for learning Agile terms via flashcards.
Built as an early prototype for [Cards Against Developers](https://cloudshock.dev/cards/documentation/)
before pivoting to the static Vanilla JS version ([agilecards-js](https://github.com/cloudshockdev/agilecards-js)).

## Features

- Single-page flashcard view with flip animation
- Next/Previous/Shuffle navigation
- Demo data: 15+ Agile terms (Scrum, Kanban, XP)
- RESTful API for cards

## Tech Stack

- Ruby on Rails 8
- SQLite in dev/prod
- Tailwind / Stimulus for frontend

## Quick Start

1. Ensure Ruby/Rails are installed (`ruby` 3.3+ and `rails`).
2. Clone: `git clone https://github.com/cloudshockdev/agilecards-ruby.git && cd agilecards-ruby`
3. Install deps: `bundle install`
4. DB: `bin/rails db:create db:migrate db:seed`
5. Run: `bin/rails server`
6. Visit `http://localhost:3000`
