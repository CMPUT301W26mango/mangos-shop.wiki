### Entrant

| Responsibilities | Collaborators |
|---|---|
| Store entrant information | EventListUI |
| Store device ID for easy login | Event |
| Allow entrant to create/edit/delete profile | LotteryManager |
| Manage notification settings | LocationManager |
| Request to join/leave waiting list | NotificationManager |
| Request to see list of events | |
| Request to see event details | |
| Filter events based on my interests and availability | |
| Request to view event registration history | |
| Accept/decline invitation to join event | |
| Provide location access if needed in event registration | |

--- 

### Organizer

| Responsibilities | Collaborators |
|---|---|
| Create/edit events | Event |
| Set registration period for event | EventListUI |
| Enable/disable geolocation requirement for events | NotificationManager |
| Request to see map of entrants in waiting list | LotteryManager |
| Upload/update event poster with event details | ImageManager |
| Trigger lottery draw/re-draw | LocationManager |
| Send appropriate notifications to different entrants | |
| View waiting list | |
| View selected, enrolled, cancelled entrants | |
| Export enrolled entrants as CSV | |

---

### Admin

| Responsibilities | Collaborators |
|---|---|
| Delete events | Entrant |
| Delete entrant and organizer profiles | Organizer |
| Remove images | Event |
| Browse events and profiles | EventListUI |
| See all notification logs | NotificationManager |
| | ImageManager |

---

### Event

| Responsibilities | Collaborators |
|---|---|
| Store event details & poster | Entrant |
| Store geolocation details if enabled | EventListUI |
| Display event details & poster | Organizer |
| Maintain waiting list | LotteryManager |
| Keep track of entrant status (Waiting, Chosen, Accepted, Rejected) by pulling data from Firebase | ImageManager |
| Enforce event registration deadline and capacity | LocationManager |
| Display criteria or guidelines for the lottery selection process | EventFirebaseManager |

---

### EventListUI

| Responsibilities | Collaborators |
|---|---|
| Fetch list of events from Firebase | EventFirebaseManager |
| Show entrants list of events from Firebase with poster image | Entrant|
| Give entrant option to filter list based off of preferences | Admin|
| Display event details when event is clicked |
| Display button to show lottery criteria/guidelines |
| Display button to scan event QR codes |

---

### LotteryManager

| Responsibilities | Collaborators |
|---|---|
| Randomly select specified number of entrants from waiting list | Event |
| Re-draw participant if they decline invitation | Entrant |
| Keep track of lottery results | NotificationManager |
| Trigger notifications for selected/unselected entrants | |

---

### NotificationManager

| Responsibilities | Collaborators |
|---|---|
| Send targeted notifications to entrants | Entrant |
| Enforce entrant notification preferences | Admin |
| Store log of all notifications | Organizer |
| Display log of notifications upon admin request | Event |

---

### ImageManager

| Responsibilities | Collaborators |
|---|---|
| Store event posters | Admin |
| Replace/update existing posters | Organizer |
| Delete posters upon admin request | Event |
| Enforce required image size & format | |

---

### LocationManager

| Responsibilities | Collaborators |
|---|---|
| Store entrant geolocation when allowed | Organizer |
| Display geographic location after they have signed up for an event | Event |
| Request to track entrant device location | Entrant |
| Provide location data for map display | |

### UserFirebaseManager

| Responsibilities | Collaborators |
|---|---|
| Store email name phone and role for each user | Organizer |
| Keep track if user has requested to be admin|Entrant  |
| Track if user is admin|Admin|
| Provide user info when requested by app | |

### EventFirebaseManager

| Responsibilities | Collaborators |
|---|---|
| Store event with unique EventID| Event |
| Store event information (name, capacity, date, description, type, geolocation requirement, location, waiting list size, organizer name, image URL, QR code, registration dates)| Admin|
| Request to track entrant device location | |
| Provide all event information when requested by app | |


### SignupUI

| Responsibilities | Collaborators |
|---|---|
| Display input fields for user sign-up(name, email, phone number | UserFirebaseManager|
| Allow user to sign-up as entrant, organizer,or admin | Entrant|
| Create new profile on Firebase after sign-up is confirmed| Admin|
||Organizer |

### EventDetailsUI

| Responsibilities | Collaborators |
|---|---|
| Display event details (poster, title, type, date, registration dates, organizer name) | EventFirebaseManager|
| Show lottery info and guidelines/criteria| Entrant|
| Provide register button for user registration| Admin|
|| Organizer|

### EventCreationUI

| Responsibilities | Collaborators |
|---|---|
| Display input fields for organizers to create events (name, type, date, registration dates, poster upload, etc.)| EventFirebaseManager|
| Add event to Firebase database after "Create Event" is clicked| Organizer |


### BrowseProfileUI

| Responsibilities | Collaborators |
|---|---|
| Display list of profiles for admin to view| UserFirebaseManager|
| Allow admin to delete profiles| Admin |
| | Entrant|


### EditProfileUI

| Responsibilities | Collaborators |
|---|---|
| Allow users edits/delete their profiles| UserFirebaseManager|
| | Admin |
| | Organizer |
| | Entrant|