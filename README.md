# Flutter CRUD API

A Flutter app that performs create, update and delete operations on posts through a REST API, using [JSONPlaceholder](https://jsonplaceholder.typicode.com) as the backend.

---

## Features

- **Create** a post from a dialog form with input validation
- **Update** a post and reflect the returned data in the list
- **Delete** a post and remove it from the list
- Success and error feedback with snack bars
- Custom typography with Google Fonts (Montserrat)

## How it works

JSONPlaceholder is a fake REST API: it accepts `POST`, `PUT` and `DELETE` requests and returns realistic responses, but does not save changes on the server. The app keeps the resulting posts in local state so the list updates as you work, and resets when the app restarts.

## Getting started

```bash
flutter pub get
flutter run
```

## Tech stack

Flutter · `http` · `intl` · `google_fonts`
