## Database
### Database Schema
1. [Team](#team)
2. [Event](#event)
3. [Placement](#placement)
### Reference
1. [Table Key](#table-key)
***
## Database Schema
### Team
| Field        | Type        | Description |
| ------------ | ----------- | ----------- |
| **id**       | **int**     | **Unique integer that identifies a team** |
| name         | varchar     | Name of the team |
| organization | varchar     | Organization that manages the team |
| email        | varchar     | Email which users can contact to reach the team management |
| phone_number | varchar(10) | Phone number which users can contact to reach the team management |
| description  | text        | Description of the team (can contain history, values, etc) |
***
### Event
| Field        | Type    | Description |
| ------------ | ------- | ----------- |
| **id**       | **int** | **Unique integer that identifies an event** |
| name         | varchar | Name of the event |
| organization | varchar | Organization that manages the event |
***
### Placement
| Field        | Type    | Description |
| ------------ | ------- | ----------- |
| **id**       | **int** | **Unique integer that identifies an event** |
| _team_id_    | _int_   | _The team which is related to this placement_ |
| _event_id_   | _int_   | _The event which is related to this placement_ |
| placement    | int     | Placement that the team achieved in the event |
***
### Table Key
| Symbol/Styling | Meaning     |
| :------------: | ----------- |
| **bold**       | Primary Key |
| _italics_      | Foreign Key/Reference |