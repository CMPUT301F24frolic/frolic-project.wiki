Check User Stories for more ideas on classes to add

# Users (Abstract Class)
| Responsibilities | Collaborators       |
|------------------|---------------------|
| Keeps personal information about the user                 | UsersDB                    |
| Keeps a list of events the user is on the waiting list for (if any)                 | Entrant                    |
| Keeps a list of events the user is organizing (if any)                 | Organizer                    |
|                  |                     |

## UsersDB

| Responsibilities | Collaborators       |
|------------------|---------------------|
| Create a new user with a name, email, and optional phone number                 | UsersDBConnector                    |
| Update a user with new personal information when needed                 | Users                    |
| Read the information of a user in the Firebase Firestore database                 |                     |
| Delete a user in the Firebase Firestore database                 |                     |

## UsersDBConnector

| Responsibilities | Collaborators       |
|------------------|---------------------|
| Connects to Firebase Firestore database                 | UsersDB                    |

# Organizer

## OrganizerActivity

| Responsibilities | Collaborators       |
|------------------|---------------------|
| Organizer creates new events sets details, uploads images and generates QR codes. (CreateEventActivity)                 |                     |
| View and manage the waiting list and select participants by the lottery (EventMonitoringActivity).                  |                     |
| Manage confirmed participants, and handle cancellations (AttendeeManagementActivity).                 |                     |


## OrganizerController

| Responsibilities | Collaborators       |
|------------------|---------------------|
|Handles event creation, lottery drawing, QR code generation, and attendee management.                  |                     |
|                  |                     |
|                  |                     |


## Organizer

| Responsibilities | Collaborators       |
|------------------|---------------------|
| Create and publish events with details (Time, location, capacity, and registration period).                  | Event                     |
| Upload promotional images for events.                  | Entrant                     |
| Generate QR codes for events.                  | Lottery System                    |
| Monitor the waiting list.                 | QR code                    |
| Draw lottery participants from waiting list.                 |                     |
| Manage attendee list and handle cancellations.                 |                     |
|                  |                     |

# Entrant

## EntrantActivity

| Responsibilities | Collaborators       |
|------------------|---------------------|
| Shows the list of available events.                 |                     |
| Displays entrant profile details and registered events.                 |                     |
| View event details and join waiting list.                 |                     |


## EntrantController

| Responsibilities | Collaborators       |
|------------------|---------------------|
| Manages interaction between entrant events and notifications.                 |                     |
|                  |                     |
|                  |                     |

## Entrant

| Responsibilities | Collaborators       |
|------------------|---------------------|
| View available events and register interest.                 | Event                    |
| Join the waiting list for an event.                  | Notification system                    |
| Receive notifications for successful selection or rejection.                  | Lottery System                    |
| View personal profile and events signed up for.                 | QR code                    |

# Administrator

## AdministratorActivity

| Responsibilities | Collaborators       |
|------------------|---------------------|
| Admin views system status, metrics and manages the roles.                 |                     |
|                  |                     |
|                  |                     |


## AdministratorController

| Responsibilities | Collaborators       |
|------------------|---------------------|
| Manages system monitoring and user role assignments.                 |                     |
|                  |                     |
|                  |                     |

## Administrator

| Responsibilities | Collaborators       |
|------------------|---------------------|
| Controls system infrastructure ensuring there are no issues                 | Organizer                    |
| Manage Firebase integration and data storage.                 | Entrant                    |
| Assign roles and privileges for other actors (Entrant, Organizer).                 | Database (firebase)                    |
| View system usage metrics.                 |                     |
|                  |                     |

# Event

## EventActivity

| Responsibilities | Collaborators       |
|------------------|---------------------|
| Displays event details and information                 | EventDB                    |
| Displays the size of the waitlist                 | EventController                    |
| Displays the remaining time left on the lottery                 | Event                    |
| Displays a button to allow the user to join the waitlist                 |                     |
| Displays a button to allow the user to leave the waitlist                 |                     |


## EventController

| Responsibilities | Collaborators       |
|------------------|---------------------|
| Handles event creation, updates, waiting list management, and participant selection.                 |                     |
|                  |                     |
|                  |                     |


## EventDB

| Responsibilities | Collaborators       |
|------------------|---------------------|
| Store event details (name, location, capacity, registration period).                 |                     |
|                  |                     |
|                  |                     |

## Event

| Responsibilities | Collaborators       |
|------------------|---------------------|
| Manage events waiting list.                | Entrant                    |
| Provide a lottery mechanism for drawing the participants.                  | Organizer                    |
| Handle event cancekkations and fill vacant spots.                 | QR code                    |
| Generate QR codes for event promotion.                 | Lottery System                    |

# QRCode

## QRCodeController

| Responsibilities | Collaborators       |
|------------------|---------------------|
| Manages QR cide generation for events and scanning for entrants.                 |                     |
|                  |                     |
|                  |                     |


## QRCodeActivity

| Responsibilities | Collaborators       |
|------------------|---------------------|
| Allows entrants to scan QR code and access event details.                 |                     |
|                  |                     |
|                  |                     |

## QRCodeDB

| Responsibilities | Collaborators       |
|------------------|---------------------|
|                  |                     |
|                  |                     |
|                  |                     |

## QRCode

| Responsibilities | Collaborators       |
|------------------|---------------------|
| Generates QR cide for events.                 | Entrant                    |
| Allow entrants to scan QR code to view event details and join the waiting lists.                 | Event                     |
|                  |                      |

