# Reservation System
The following outlines the details of the Cloud Functions used within the reservation system, including their functionality, expected inputs and outputs, and their role in the overall service-oriented architecture.
## CreateReservation
Creates a new reservation in the system by assigning an available table for the requested date and time, then stores this reservation in Firestore.
### Input Parameters
* **date:** The date for the reservation (YYYY-MM-DD).
* **time:** The time for the reservation in 24-hour format (HH:MM).
* **name:** The name under which the reservation is booked.
* **invitees:** The number of guests included in the reservation.


**Example**
```
 {
  "date": "2024-03-31",
  "time": "13:00",
  "name": "Adri",
  "invitees": 4
}
```

### Output
A JSON object containing either a confirmation message with the assigned table number or an error message detailing why the reservation could not be made.


**Example**
```
 {
  "message": "Reservation successfully created with table #2"
}
```
## RecommendReservationTime
Recommends optimal reservation times based on the requested meal type and date, taking into account current table availability and demand.
### Input Parameters
* **mealType:** The type of meal for the reservation (brunch, lunch, coffee, dinner).
* **date:** The date for which the reservation time recommendation is sought (YYYY-MM-DD).


**Example**
```
 {
  "mealType": "lunch",
  "date": "2024-03-31"
}
```

### Output
A JSON object listing a recommended time for the reservation based on availability.


**Example**
```
 {
  "date": "2024-03-31",
  "mealType": "lunch",
  "availabilities": [
    {
      "hour": "12:00",
      "availableTables": 2
    },
    {
      "hour": "13:00",
      "availableTables": 3
    }
  ],
  "bestHour": {
    "hour": "13:00",
    "availableTables": 3
  }
}
```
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


**Example**
```
 [
    {
        "start": "March 31, 2024 at 11:00:00 AM UTC-6",
        "end": "March 31, 2024 at 12:00:00 PM UTC-6",
        "name": "John Doe",
        "invitees": 3,
        "table": 1
    },
    ...
]
```

# Recommendation System

## Funcionamiento
Esta función permite dado un input del usuario consistente en algunas elecciones de menu, le realiza la recomendación del tipo de elemento solicitado.

Existen tres tipos de items en el menu
* main_dish: plato principal
* drink: bebida
* dessert: postre

El usuario puede escoger de nuestro menu hasta dos de los anteriores elementos y solicita como recomendación el elemento del tipo restante. También puede escoger un único elemento y solicitar los otros dos restantes. Finalmente como caso extremo puede no presentar ninguna preferencia y solicitar las tres recomendaciones. O puede ingresar los tres platos, en cuyo caso no se le recomendará nada y simplemente se le redirigiran los platos que ya presentó

## Input

Como input se recibe un objecto en formato json, con la siguiente estructura

```
{
    "meal":{
        "main_dish":"Pizza",
        "drink":"coke",
        "dessert":"ice cream"
    },
    "recommendation_of":["drink"]
}

```
Cabe resaltar que al enviar inputs,este servicio realiza verificaciones de entrada, en este caso, se verifica que "meal" sea un objecto con los campos especificados, además que estos campos deben tener un valor string cada uno. Por otro lado se verifica que "recommendation_of" exista además que su valor debe ser una lista de string, donde los únicos posibles string validos son: "main_dish", "coke" y "dessert"

## Output
```
{
    "meal":{
        "main_dish":"Pizza",
        "drink":"coke",
        "dessert":"sweets"
    },
    "recommendation_of":["drink"]
}
```
