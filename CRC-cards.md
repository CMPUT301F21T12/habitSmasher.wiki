Here, you'll find a collection of all CRC cards relating to this project.

### Habit
```
Name: Habit

Responsibilities: Store the attributes of a specific habit. 
This includes a title, reason, date, and optional comment.

Collaborators: Habit list, User, Habit event
```
### Habit list
```
Name: Habit List

Responsibilities: Store habits, as well as allow for habit interaction functionality.

Collaborators: Habit
```

### User
```
Name: User

Responsibilities: Store the user's information, 
including first name, last name, email, username, 
profile picture, number of followers and following, 
notifications, along with the list of habits to 
completed for the day. 

Collaborators: Habit list, Habit, Notification. 
```
### Habit event
```
Name: Habit Event

Responsibilities: Store the relevant information of a specific habit event, 
such as the date of the event, its comment and its location.

Collaborators: Habit, User
```
### Notification
```
Name: Notification

Responsibilities: Represent a notification, such as a follow request. Store information specific 
to some notifications (eg. a message would have the message attached, while a follow request would not)

Collaborators: User
```







