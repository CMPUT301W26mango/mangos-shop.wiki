### User

| Responsibilities | Collaborators |
|---|---|
| Store entrant information | EventList |
| Store device ID for easy login | Event |
| Allow user to create/edit/delete profile | LotteryManager |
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
| Set registration period for event | EventList |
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
| Delete events | User |
| Delete user and organizer profiles | Organizer |
| Remove images | Event |
| Browse events and profiles | EventList |
| See all notification logs | NotificationManager |
| | ImageManager |

---

### Event

| Responsibilities | Collaborators |
|---|---|
| Store event details & poster | User |
| Store geolocation details if enabled | EventList |
| Display event details & poster | Organizer |
| Maintain waiting list | LotteryManager |
| Keep track of entrant status (Waiting, Chosen, Accepted, Rejected) by pulling data from Firebase | ImageManager |
| Enforce event registration deadline and capacity | LocationManager |
| Display criteria or guidelines for the lottery selection process | |

---

### EventList

| Responsibilities | Collaborators |
|---|---|
| Show users list of events from Firebase | Event |
| Give user option to filter list based off of preferences | User |
| | Admin |

---

### LotteryManager

| Responsibilities | Collaborators |
|---|---|
| Randomly select specified number of entrants from waiting list | Event |
| Re-draw participant if they decline invitation | User |
| Keep track of lottery results | NotificationManager |
| Trigger notifications for selected/unselected entrants | |

---

### NotificationManager

| Responsibilities | Collaborators |
|---|---|
| Send targeted notifications to entrants | User |
| Enforce user notification preferences | Admin |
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
| Request to track user device location | User |
| Provide location data for map display | |




### LotteryManager

| Responsibilities | Collaborators |
|---|---|
| Randomly select specified number of entrants from waiting list | Event |
| Re-draw participant if they decline invitation | Event |
| Keep track of lottery results | User |
| Trigger notifications for selected/unselected entrants | NotificationManager |

### NotificationManager

| Responsibilities | Collaborators |
|---|---|
| Send targeted notifications to entrants | User |
| Enforce user notification preferences | User |
| Store log of all notifications | Admin |
| Display log of notifications upon admin request | Organizer |

### ImageManager

| Responsibilities | Collaborators |
|---|---|
| Store event posters | Event |
| Replace/update existing posters | Organizer |
| Delete posters upon admin request | Admin |
| Enforce required image size and format | Event |

### LocationManager

| Responsibilities | Collaborators |
|---|---|
| Store entrant geolocation when allowed | Event |
| Display geographic location after signup | Organizer |
| Request device location permission | User |
| Provide location data for map display | Event |

