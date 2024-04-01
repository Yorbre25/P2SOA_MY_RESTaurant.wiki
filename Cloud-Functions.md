# Reservation System
The following outlines the details of the Cloud Functions used within the reservation system, including their functionality, expected inputs and outputs, and their role in the overall service-oriented architecture.
## Create Reservation
Creates a new reservation in the system by assigning an available table for the requested date and time, then stores this reservation in Firestore.
### Input Parameters
* **date:** The date for the reservation (YYYY-MM-DD).
* **time:** The time for the reservation in 24-hour format (HH:MM).
* **name:** The name under which the reservation is booked.
* **invitees:** The number of guests included in the reservation.
### Output
A JSON object containing either a confirmation message with the assigned table number or an error message detailing why the reservation could not be made.
## Recommend Reservation Time
Recommends optimal reservation times based on the requested meal type and date, taking into account current table availability and demand.
### Input Parameters
* **mealType:** The type of meal for the reservation (brunch, lunch, coffee, dinner).
* **date:** The date for which the reservation time recommendation is sought (YYYY-MM-DD).
### Output
A JSON object listing a recommended time for the reservation based on availability.