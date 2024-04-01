# Reservation System
The following outlines the details of the Cloud Functions used within the reservation system, including their functionality, expected inputs and outputs, and their role in the overall service-oriented architecture.
## CreateReservation
Creates a new reservation in the system by assigning an available table for the requested date and time, then stores this reservation in Firestore.
### Input Parameters
* **date:** The date for the reservation (YYYY-MM-DD).
* **time:** The time for the reservation in 24-hour format (HH:MM).
* **name:** The name under which the reservation is booked.
* **invitees:** The number of guests included in the reservation.
### Output
A JSON object containing either a confirmation message with the assigned table number or an error message detailing why the reservation could not be made.
## RecommendReservationTime
Recommends optimal reservation times based on the requested meal type and date, taking into account current table availability and demand.
### Input Parameters
* **mealType:** The type of meal for the reservation (brunch, lunch, coffee, dinner).
* **date:** The date for which the reservation time recommendation is sought (YYYY-MM-DD).
### Output
A JSON object listing a recommended time for the reservation based on availability.
## CheckTableAvailability
Checks table availability between given start and end times. It filters through all reservations to find which tables are already booked within the specified timeframe and returns a list of tables that are still available. This function is used internally to assist other endpoints, such as /create-reservation and /recommend-reservation-time, in determining table availability for new reservations.
### Input Parameters
* **start:** Start timestamp of the reservation period.
* **end:** End timestamp of the reservation period.
### Output 
Returns an array of table numbers that are available for reservation between the specified start and end times.
## GetReservations
Retrieves all existing reservations from the Firestore database and formats their start and end times to the UTC-6 timezone for display.
### Output
A JSON object containing an array of reservations, each with formatted start and end times, the name of the reservation holder, the number of invitees, and the table number.
### Example Output
`[
    {
        "start": "March 31, 2024 at 11:00:00 AM UTC-6",
        "end": "March 31, 2024 at 12:00:00 PM UTC-6",
        "name": "John Doe",
        "invitees": 3,
        "table": 1
    },
    ...
]`
