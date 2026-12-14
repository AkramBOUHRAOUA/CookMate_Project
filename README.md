# CookMate

An Android app we started as a group project (team RAAA) during my degree. The idea: keep track of what's in your kitchen, get recipe ideas from what you already have, and turn what's missing into a shopping list. It was also meant to handle food for pets.

The project began with a full specification, which is in `about/` along with the Gantt chart, the UML diagram and the wireframes. The app itself only got as far as the first screens:

- a home screen where you choose to log in, sign up or continue as a guest
- sign-up and login with Firebase Authentication
- a "today" screen that greets you with the nickname stored in Firestore

The ingredients, recipes and shopping list are designed in the specification but not built yet.

## Running it

Open the `CookMate/` folder in Android Studio and run the `app` configuration on an emulator or a phone. Login needs a Firebase project; the app reads its settings from `app/google-services.json`.
