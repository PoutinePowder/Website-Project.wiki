### Database Schema
Team/Event Data
1. [Organization](#organization)
2. [Team](#team)
3. [Event](#event)
4. [Attends](#attends)
5. [Race](#race)
6. [Placement](#placement)

User Data
1. [User](#user)
2. [Participant](#participant)
### References
1. [Table Key](#table-key)
***
## Team/Event Data
Data that hold all information about events and teams which contains placements, team contact information, event information, etc.
***
### Organization
Table Name: organization
| Field        | Type        | Relationship | Description |
| ------------ | ----------- | :----------: | ----------- |
| **id**       | **int**     |              | **Unique integer that identifies an organization** |
| name         | varchar     |              | Name of the team |
***
### Team
Table name: team
| Field             | Type        | Relationship | Description |
| ----------------- | ----------- | :----------: | ----------- |
| **id**            | **int**     |              | **Unique integer that identifies a team** |
| name              | varchar     |              | Name of the team |
| _organization_id_ | _varchar_   | _1:m_        | _Organization that manages the team_ |
| email             | varchar     |              | Email which users can contact to reach the team management |
| phone_number      | varchar(10) |              | Phone number which users can contact to reach the team management |
| description       | text        |              | Description of the team (can contain history, values, etc) |
***
### Event
Table name: event
| Field             | Type      | Relationship | Description |
| ----------------- | --------- | :----------: | ----------- |
| **id**            | **int**   |              | **Unique integer that identifies an event** |
| name              | varchar   |              | Name of the event |
| _organization_id_ | _varchar_ | _n:m_        | _Organization that manages the event_ |
| start_date        | date      |              | Date the event started |
| end_date          | date      |              | Date the event ended |
***
### Attends
Table name: attends
| Field        | Type    | Relationship | Description |
| ------------ | ------- | :----------: | ----------- |
| **id**       | **int** |              | **Unique integer that identifies a user** |
| _team_id_    | _int_   | _n:m_        | _The team which is going to this event_ |
| _event_id_   | _int_   | _n:m_        | _The event which is the team attends_ |
| status       | boolean |              |  Did a moderator verify that the team attended the event? |
***
### Race
Table name: race
| Field        | Type    | Relationship | Description |
| ------------ | ------- | :----------: | ----------- |
| **id**       | **int** |              | **Unique integer that identifies a user** |
| _attend_id_  | _int_   | _n:m_        | _Selects the attendance id for the team at this event_ |
| Race Type    | varchar |              | What type of race did the team participate in |
| Division     | varchar |              | What division did the team participate in? |
| status       | boolean |              |  Did a moderator verify that the team entered this race? |
***
### Placement
Table name: placement
| Field        | Type    | Relationship | Description |
| ------------ | ------- | :----------: | ----------- |
| **id**       | **int** |              | **Unique integer that identifies a placement** |
| _race_id_    | _int_   | _n:m_        | _The race in associated with this placement_ |
| time         | time    |              | Recorded time |
| placement    | int     |              | Placement that the team achieved in the event |
| status       | boolean |              |  Did a moderator verify that the team got this placement in this event?|
***
## User Data
### User
Table name: user
| Field             | Type        | Relationship | Description |
| ----------------- | ----------- | :----------: | ----------- |
| **id**            | **int**     |              | **Unique integer that identifies a user** |
| fname             | varchar     |              | First name of the user |
| lname             | varchar     |              | Last name of the user |
| email             | varchar     |              | Email of the user |
| password          | varchar     |              | Account password |
***
### Participant
Table name: participant
| Field        | Type    | Relationship | Description |
| ------------ | ------- | :----------: | ----------- |
| **id**       | **int** |              | **Unique integer that identifies a user** |
| _race_id_    | _int_   | _n:m_        | _The race that this user attended_ |
| position     | varchar |              | Position that the user was in during the race (coach, front dude, paddler)|
| status       | boolean |              |  Did a moderator verify that this user was on the team for this event? |
***
## Table Key
| Symbol/Styling | Meaning     |
| :------------: | ----------- |
| **bold**       | Primary Key |
| _italics_      | Foreign Key/Reference: all will contain a relationship (1:1, 1:m, n:m) |