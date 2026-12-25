# Movie Ticket Reservation System

Lets customers reserve cinema seats online.

## Features

- Users register, browse movies, book seats and print invoices
- Admins add movies with images and view bookings and users

## Built with

- PHP
- MySQL (MySQLi)
- Bootstrap
- jQuery
- DataTables
- Chart.js

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP and MySQL server.
2. Clone the repository into your web root (`htdocs` in XAMPP):

   ```bash
   git clone https://github.com/code-preacher/Movie_Ticketing_System.git
   ```
3. Extract this archive into the folder that contains it. It holds the CSS, JavaScript, image or other asset files: `extract_here.zip`.
4. Create a MySQL database named `movie` and import `sql/movie.sql` (for example in phpMyAdmin).
5. Set your database host, user and password in `classes/db/db.php`.
6. Start Apache and MySQL, then open `http://localhost/Movie_Ticketing_System/`.

## Database tables

`login`, `movie_booking_info`, `movie_info`, `user`

## Project structure

| Folder | Contents |
| --- | --- |
| `admin/` | Admin pages |
| `api/` | API file |
| `classes/` | Database, CRUD and login classes |
| `config/` | Startup file |
| `library/` | Helper functions |
| `sql/` | Database file |
| `user/` | User pages |
