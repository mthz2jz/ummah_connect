# ummah_connect

# 1. Group Members :
  Izzuddin Nurasheed b. Abd Rashid 2226833 - Responsible for writing section 2 - 5
  Muhammad Danish Hakimi b. Nuar 2224997 - Responsible for section 6 - 8
  Muhammad Ghazi b. Khairi 2229607 - Responsible for section 9 - 11

# 2. Group title : Ummah_connect

# 3. Introduction :
   Problem Statement -> By visiting the mosque, you will always notified of future events by your local mosque, but what if you are unable to come because of personal issues, how would someone gain information of it, of course you can ask someone that attends the mosque, but what hypothetically he is also unaware? With modern technology, this issue that may be once in a few month can help resolved or at least make life more easier.
    Motivation -> This is one of the ways to invite people to go pray at the mosque and attend to the activities more, by knowing what is coming by simply opening their phone. This app is also easier for mosque staff to inform any sudden changes of the event easier.
    Relevance -> AI's existence can help individual or group of people to promote their product or even to create a product to sell. We can take the same concept with our local mosque, specifically to invite people to come attend their event, for example, a special ustaz from far away come to our mosque to do a sunat prayer together and give a lecture (ceramah).

# 4. Objectives : 
  Main objective of this app is to simplify the mosque staff's job easier by allowing them to give updates and promote events by using their device whenever and wherever they are, they don't need to be waiting for the next prayer to tell them about what's coming up and easily share their event through the app.

# 5. Target Users:
  This app targets mosque's staffs and local community of the mosque for easier communication or feedback between each other.

# 6. Features & Functionalities

| Module | Features | Main UI components |
|---|---|---|
| Authentication | Register, log in, log out, member and organiser roles | Forms, validators, snack bars |
| Events | Live list, search, details | GridView, cards, search field |
| Organiser | Create, edit, delete, poster upload | Form, dropdown, date and time pickers |
| RSVP | Join, cancel, capacity limit, My RSVPs | Buttons, ListView |
| Announcements | Read, post, delete | Cards, dialog |

## 7. UI Mock-up

<table>
  <tr>
    <th>Login</th>
    <th>Event List</th>
    <th>Event Details</th>
  </tr>
  <tr>
    <td><img width="250" alt="Login screen" src="https://github.com/user-attachments/assets/6fa213b8-a5fc-44bc-831c-1061f61547c3" /></td>
    <td><img width="250" alt="Event list" src="https://github.com/user-attachments/assets/7fa6af61-80a4-4474-9fd0-1a94601c2bf0" /></td>
    <td><img width="250" alt="Event details" src="https://github.com/user-attachments/assets/c8d7f044-d53c-4e90-a0ac-a20ebcd2b94d" /></td>
  </tr>
  <tr>
    <th>Event Form</th>
    <th>My RSVPs</th>
    <th>Announcements</th>
  </tr>
  <tr>
    <td><img width="250" alt="Event form" src="https://github.com/user-attachments/assets/c9fff09a-fbe8-493c-9e26-8b038c12e37b" /></td>
    <td><img width="250" alt="My RSVPs" src="https://github.com/user-attachments/assets/7b081982-e2b7-4fb0-8ca8-fcbc5f9c7e27" /></td>
    <td><img width="250" alt="Announcements" src="https://github.com/user-attachments/assets/eb93241b-8bd3-4d3a-b14c-94d3ec07eb71" /></td>
  </tr>
</table>

## 8. Architecture and Technical Design

### Widget structure

```mermaid
flowchart TD
  App[MyApp: MaterialApp.router] --> Login[LoginScreen]
  App --> Register[RegisterScreen]
  App --> List[EventListScreen]
  List --> Card[Event cards]
  List --> Detail[EventDetailScreen]
  Detail --> Button[RsvpButton]
  List --> Form[EventFormScreen]
  Detail --> Form
  List --> Mine[MyRsvpsScreen]
  List --> News[AnnouncementsScreen]
  List --> Profile[HomeScreen: profile]
```

### Layers

```mermaid
flowchart LR
  UI[Screens and widgets] --> P[AppAuth provider]
  UI --> S[Event, RSVP and Announcement services]
  P --> A[Firebase Authentication]
  P --> F[(Cloud Firestore)]
  S --> F
```

### Folder structure

```
lib/
  core/       router, theme
  models/     event
  providers/  app_auth
  services/   event, rsvp, announcement
  widgets/    rsvp_button
  screens/    auth, events, organiser, rsvp, announcements, home
```

### State management
- **Provider** (`AppAuth`, a `ChangeNotifier`) holds the login state, name and role.
- **StreamBuilder** updates screens when Firestore data changes.
- **setState** handles local state such as search text and loading buttons.

### Navigation and packages
- **go_router** with named routes. Logged-out users are redirected to login.
- **Packages:** provider, go_router, firebase_core, firebase_auth, cloud_firestore, image_picker, intl.

# 9. Data Model

The Entity Relationship Diagram (ERD) illustrates the relationships between users, events, RSVPs and announcements.

![Ummah Connect ERD](diagram/ummah_connect_erd.png)

# 10. Flowchart / Sequence Diagram

The following flowchart illustrates the main application flow, including user authentication, event browsing, event registration, RSVP management and announcement management.

![Ummah Connect Flowchart](diagram/ummah_connect_flowchart.png)

# 11. References

Dart. (2026, August 24). *Dart documentation*. https://dart.dev/guides

Flutter. (2026, November 17). *Flutter documentation*. https://docs.flutter.dev/

Flutter. (2026, November 23). State management options. https://docs.flutter.dev/data-and-backend/state-mgmt/options

Firebase. (2026, December 12). Firebase documentation. https://firebase.google.com/docs

Google. (2026). Material Design 3. https://m3.material.io

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Learn Flutter](https://docs.flutter.dev/get-started/learn-flutter)
- [Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Flutter learning resources](https://docs.flutter.dev/reference/learning-resources)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.
