# CS360
# Event Tracker

Note: Some of this is planned as I am resubmitting corrections that may not be graded by the time this part of the assignmnet is due.

## Project Overview

Event Tracker is an Android application for people who want to keep important event details organized in one place. Users can create an account, sign in, add events, view them in a grid, edit their details, and delete events they no longer need. The app stores account and event information in a persistent SQLite database. It also includes an optional SMS reminder feature that users can choose to use.

The app is designed to make it easier to keep track of event names, dates, times, and descriptions without relying on a separate paper calendar or temporary in-app data.

## User Interface and Features

The app includes a login and account-creation screen, an events screen, an add/edit event form, and a notification screen. The events screen displays saved events in a two-column grid. The form includes date and time pickers, and users can enter an event description. The notification screen lets users request SMS permission and send an event reminder.

The interface was designed to make common actions straightforward. Labels identify each field, password characters are hidden while being entered, and validation messages explain when required information is missing. An empty-state message helps new users understand how to get started. The app also asks users to confirm before deleting an event, reducing the chance of accidental removal. SMS is optional, so declining that permission does not prevent users from managing their events.

## Development Approach

I developed the app incrementally, building on the interface from the earlier project and connecting its screens to the application logic and database. I used Kotlin and Jetpack Compose for the interface and created an `EventDatabaseHelper` class to handle SQLite operations. The database stores user accounts and event records, while the app’s screen state determines which screen or form is shown.

I used clear names, comments, and separate functions for major screens and database tasks to make the code easier to follow and maintain. These strategies can help in future projects by making it easier to test one feature at a time, identify problems, and extend the app without putting all of the logic in a single class.

## Testing

I used the Android Emulator to test the app’s main user flows, including account creation and sign-in, adding and viewing events, editing event details, and deleting events. I also checked that event data remained available after closing and reopening the app. For SMS, I tested the permission flow both when permission was granted and when it was denied, confirming that the event-tracking features remained available after denial.

Testing is important because code that compiles may still behave incorrectly when a user moves between screens or enters unexpected information. Testing these flows helped me check that the interface, database, and permission handling worked together as intended.

## Challenges and Innovation

One challenge was turning an interface prototype into an app that saves and retrieves data instead of relying on temporary values. I addressed this by adding SQLite tables and connecting the event form and event grid to database operations. I also needed the same form to support both creating and editing an event. Reusing the form and passing in the selected event allowed it to show existing values during editing while remaining blank for a new event.

Another design challenge was handling an optional SMS feature without making it a requirement for using the app. I used Android’s permission flow so the user can decide whether to allow SMS, while the rest of the event-tracking functionality remains available.

## Skills Demonstrated

I was particularly successful in implementing the event database and connecting it to the app’s grid and forms. The app supports creating, reading, updating, and deleting events, and the persistent database keeps saved event information available between sessions. This component demonstrates how the interface, application logic, and data storage work together to support the user’s needs.
