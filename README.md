# Simple Forum Application

Simple Forum Application is a PHP/MySQL web application where users can register, log in, browse forum categories, and manage posts. It was one of my earlier PHP projects and helped me learn the fundamentals of server-side web development, database-backed pages, authentication, sessions, and prepared SQL statements.

## What It Does

The application provides a basic forum workflow. Users can create an account, log in, view forum categories, browse posts by category, create new posts, edit existing posts, and delete posts.

The app uses PHP for server-side routing and page rendering, MySQL for storing users, categories, and posts, and Bootstrap for the interface. It also includes session-based login state and an optional remember-me token.

## Tech Stack

* PHP
* MySQL
* PDO
* HTML
* Bootstrap
* Sessions
* Password hashing with `password_hash()`
* Password verification with `password_verify()`

## Features

* User registration with username, email, and password fields
* Login validation with hashed passwords
* Session-based login and logout
* Optional remember-me token stored in the database
* Dynamic navigation based on login state
* Forum categories loaded from MySQL
* Category-based post browsing
* Create, edit, and delete forum posts
* Input filtering and output escaping
* PDO prepared statements for database queries
* Bootstrap-based responsive layout

## What I Learned

This project was a strong early learning experience for PHP and server-side development. It helped me understand how dynamic web pages connect to a relational database, how requests are routed through a front controller, and how PHP can be organized into separate model and view files.

I also learned more about authentication basics, including password hashing, password verification, sessions, logout behavior, and remember-me tokens. Working with PDO prepared statements helped reinforce safer database access patterns and made it clearer why user input should not be inserted directly into SQL queries.

The project also gave me more confidence building a complete application flow instead of isolated pages. Registration, login, categories, posts, forms, redirects, and database functions all had to work together for the forum to feel usable.

## Development Process / AI Use

This project was built while I was first learning PHP and MySQL. I worked through the main forum features step by step: connecting to the database, loading categories, registering users, validating logins, managing sessions, and adding CRUD operations for posts.

A limitation of the project is that it is a beginner-level forum application. It does not include advanced authorization, user roles, moderation tools, or production-level security hardening. Its value is in showing my early progress with PHP, MySQL, authentication, prepared statements, and dynamic server-rendered pages.
