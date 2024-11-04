Check User Stories for more ideas on classes to add

# Identity
| Responsibilities | Collaborators       |
|------------------|---------------------|
| Stores entrant/organizer information: name, email, role, phone number in firebase.                | Organizer                     |
|                 | Entrant                    |

# RoleSelectionActivity
| Responsibilities | Collaborators       |
|------------------|---------------------|
| Allows entrants and organizers to switch roles to either be an organizer or an entrant.                 | EntrantDashboardActivity                     |
|                 | OrganizerDashboardActivity                     |

## NotifcationsActivity
| Responsibilities | Collaborators       |
|------------------|---------------------|
| Allows entrants and organizers to view their notifications.                 | Entrant                    |
|                  | Organizer                    |
|                  | EntrantDashboardActivity                    |
|                  | OrganizerDashobardActivity                     |
|                  |                     |
|                  |                     |
                    
# Organizer

## OrganizerActivity

| Responsibilities | Collaborators       |
|------------------|---------------------|
| Displays options for organizers to create or update events                  | ManageEventActivity                    |
| Organizer creates new events sets details, uploads images and generates QR codes.        | EventMonitoringActivity                    |
| View and manage the waiting list and select participants by the lottery                  | AttendeeManagementActivity                    |
| Manage confirmed participants, and handle cancellations                 |                     |

## ManageEventActivity

| Responsibilities | Collaborators       |
|------------------|---------------------|
| Displays options for the organizer to create or update an event                 | OrganizerActivity                    |
| Takes input from the organizer to set the event title                  | OrganizerController                    |
| Takes input from the organizer to set the event description                  |                     |
| Takes input from the organizer to set the event date                 |                     |
| Takes input from the organizer to set the event poster                 |                     |
| Takes input from the organizer to optionally set the limit of entrants                 |                     |
| Takes input from the organizer to optionally set the price of entry                 |                     |
| Takes input from the organizer to optionally receive notifications when entrants sign up                 |                     |

## EventMonitoringActivity

| Responsibilities | Collaborators       |
|------------------|---------------------|
| Displays the users on the waiting list                | OrganizerActivity                    |
| Displays users that cancelled while waiting                | OrganizerController                    |
| Displays a final list of entrants when the waiting time ends                |                     |
| Displays each user's locations when signing up for the event (???)                |                     |
|                 |                     |



## OrganizerController

| Responsibilities | Collaborators       |
|------------------|---------------------|
| Handles event creation, lottery drawing, QR code generation, and attendee management.                  | OrganizerActivity                    |
|                  |                     |
|                  |                     |


## OrganizerDashboard
| Responsibilities | Collaborators       |
|------------------|---------------------|
| Displays organizer buttons such as edit profile, view list of events, qr code, enrolled events, and gives organizer option to enter in their own facility ID .                | Organizer                     |
|                  | RoleSelectionActivity                    |

## Organizer

| Responsibilities | Collaborators       |
|------------------|---------------------|
| Create and publish events with details (Time, location, capacity, and registration period).                  | Event                     |
| Upload promotional images for events.                  | Entrant                     |
| Generate QR codes for events.                  | Lottery System                    |
| Monitor the waiting list.                 | QR code                    |
| Draw lottery participants from waiting list.                 |                     |
| Manage attendee list and handle cancellations.                 |                     |
| Takes organizers name,phone number, email                 |                     |
| Stores facility ID                |                     |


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

## EntrantDashboard
| Responsibilities | Collaborators       |
|------------------|---------------------|
| Entrant dashboard allows entrants to view events.                 | MyEventsActivity                    |
| Entrant dashboard allows entrants to view their enrolled events.                  | EventsListActivity                    |
| Entrant dashboard allows entrants to edit their profile.                  | QRScanActivity                    |
| Entrant dashboard allows entrants to view their notifcations.                 | RoleSelectionActivity                    |
| Entrant dashboard allows entrants to event qrcode.                  | EntrantEditProfile                    |
|                  | Entrant                    |
|                  | Event                    |
|                  | QRCodeGenerator                    |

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
| Assign roles and privileges for other actors (Entrant, Organizer).                 | AdministratorDB                   |
| View system usage metrics.                 |                     |
|                  |                     |

# Event

## MyEventsActivity
| Responsibilities | Collaborators       |
|------------------|---------------------|
| Entrants can view their enrolled events.                 | Event                    |
|                  | Entrant                    |
|                  | EntrantDashboardActivty                    |

## EventListActivity

| Responsibilities | Collaborators       |
|------------------|---------------------|
| Displays event details and information                 | EventDB                    |
| Displays the size of the waitlist                 | EventController                    |
| Displays the remaining time left on the lottery                 | Event                    |
| Displays a list with other users already in the lottery                 |                     |
| Displays a button to allow the user to join the waitlist                 |                     |
| Displays a button to allow the user to leave the waitlist                 |                     |


## EventController

| Responsibilities | Collaborators       |
|------------------|---------------------|
| Handles event creation, updates, waiting list management, and participant selection.                 | EventDB                    |
|                  | Event                    |
|                  |                     |


## EventDB

| Responsibilities | Collaborators       |
|------------------|---------------------|
| Creates the details for events (name, location, capacity, registration period).                 | EventActivity                    |
| Updates the event information in the Firebase Firestore database.                 | EventController                    |
| Reads the event information in the Firebase Firestore database.                 |                     |
| Deletes events from the Firebase Firestore database.                 |                     |

## ListEventActivity
| Responsibilities | Collaborators       |
|------------------|---------------------|
|                  |                     |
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
| Handles the storage and organization of QR codes for events.                 | QRCodeDBConnector                     |
|                  |                     |
|                  |                     |

## QRCodeDBConnector

| Responsibilities | Collaborators       |
|------------------|---------------------|
| Connects to the Firebase Firestore database.                 | QRCodeDB                     |
|                  |                     |
|                  |                     |

## QRCode

| Responsibilities | Collaborators       |
|------------------|---------------------|
| Generates QR cide for events.                 | Entrant                    |
| Allow entrants to scan QR code to view event details and join the waiting lists.                 | Event                     |
|                  |                      |

# LotterySystem

## LotterySystemController

| Responsibilities | Collaborators       |
|------------------|---------------------|
| Handles the lottery selection process and interactions with waiting lists.                 |                     |
|                  |                     |

## LotterySystem

| Responsibilities | Collaborators       |
|------------------|---------------------|
| Randomly select participants from the event waiting list.                  | Event                   |
| Handle second-draws if an initial participant declines.                 | Entrant                    |
| Update event participant list after selection.                 |                     |