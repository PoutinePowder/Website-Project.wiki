## Database
### Database Schema
**Team/Event Data**
1. [Organization](#organization)
2. [Team](#team)
3. [Event](#event)
4. [Placement](#placement)
### Reference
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
| Field             | Type      | Relationship | Description |
| ----------------- | --------- | :----------: | ----------- |
| **id**            | **int**   |              | **Unique integer that identifies an event** |
| name              | varchar   |              | Name of the event |
| _organization_id_ | _varchar_ | _n:m_        | _Organization that manages the event_ |
| start_date        | date      |              | Date the event started |
| end_date          | date      |              | Date the event ended |
***
### Placement
| Field        | Type    | Relationship | Description |
| ------------ | ------- | :----------: | ----------- |
| **id**       | **int** |              | **Unique integer that identifies a placement** |
| _team_id_    | _int_   | _n:m_        | _The team which is related to this placement_ |
| _event_id_   | _int_   | _n:m_        | _The event which is related to this placement_ |
| placement    | int     |              | Placement that the team achieved in the event |
***
### Table Key
| Symbol/Styling | Meaning     |
| :------------: | ----------- |
| **bold**       | Primary Key |
| _italics_      | Foreign Key/Reference: all will contain a relationship (1:1, 1:m, n:m) |