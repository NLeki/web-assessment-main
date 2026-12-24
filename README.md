# Book Review App

A website I built for people who love reading. You can add books, rate them and read what other people think. I made it with Node.js, Express, EJS and MySQL.

## What it does

- Make an account and log in (passwords are hashed, not saved as plain text)
- Add a book with a title, author and description
- Give a book 1 to 5 stars and write a review
- Search for books by title or author

## How to run it

1. Install Node.js and MySQL.
2. In MySQL, create the user for the app (the last two lines of `create_db.sql`) with your own password.
3. Copy `.env.example`, name the copy `.env` and write your password in it.
4. Run `npm install`, then `npm start`.
5. Open `http://localhost:3001` in your browser.

The app makes the database and tables by itself the first time it starts.

---

Made by Nataly Lekiashvili · [nleki.github.io](https://nleki.github.io)
