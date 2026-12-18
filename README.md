# Quiz App

Quiz App is a Flutter quiz game for passing a few minutes on your own. You sign in, pick one of six categories, answer a set of multiple-choice questions one at a time, and get your score at the end. Questions are bundled with the app, so it runs without a backend or an account on a server.

## What it does

- An opening screen and a login form, with validation on the email, the username and the password before you can continue
- Six categories: sports, calculating, history, geography, science and literature, each with its own colour
- One question per screen, with an animated transition between questions and answers
- A running score as you answer, and a final score screen at the end
- Play again from the score screen, straight back to the category list
- Question data kept in one place, so a category can be added by editing a single file

## Built with

- Flutter and Dart
- `google_fonts` for the typography
- Local question data in `lib/Global/quiz_data.dart`, with a colour per category
- Plain `StatefulWidget` and `setState`, with `AnimationController` for the question transitions
- Screens in `lib/Screens`: opening, login, home, category, quiz and score

## My role

A practice project I built while learning Flutter. I wrote the question data, the login validation, the quiz flow with its animations and the score screen.

## Running it

```bash
flutter pub get
flutter run
```
