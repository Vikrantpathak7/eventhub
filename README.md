# EventHub

A backend API for a simplified event ticketing platform. Users can browse events, reserve seats, and cancel reservations.

## How to Run the Project

1. Clone the repo and move into it:
   ```
   git clone https://github.com/Vikrantpathak7/eventhub.git
   cd eventhub
   ```

2. Install dependencies:
   ```
   pip install -r requirements.txt
   ```

3. Run migrations:
   ```
   python manage.py makemigrations
   python manage.py migrate
   ```

4. Start the server:
   ```
   python manage.py runserver
   ```

The API will be available at `http://127.0.0.1:8000/api/`.

## Endpoints

### Events

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/events/` | List all events. Supports `?status=` and `?venue=` filters |
| POST | `/api/events/` | Create a new event |
| GET | `/api/events/{id}/` | Retrieve a single event |
| PUT/PATCH | `/api/events/{id}/` | Update an event |
| DELETE | `/api/events/{id}/` | Delete an event |

### Reservations

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/reservations/` | List all reservations. Supports `?event_id=` filter |
| POST | `/api/reservations/` | Reserve seats for an event |
| GET | `/api/reservations/{id}/` | Retrieve a single reservation |
| POST | `/api/reservations/{id}/cancel/` | Cancel a reservation and restore its seats to the event |

## Design Decision

I kept seat deduction inside `ReservationSerializer.create()` so both the reservation and the seat count update happen together. This makes the code simpler and keeps related logic in one place. The catch is that it's not truly safe if two users book the last seat at exactly the same millisecond — both could succeed because there's a gap between checking availability and saving the new count. In a real system you'd lock the row, but for this assignment it's acceptable.