The system is an application for a restaurant where users can access the restaurant's menu, request recommendations, make reservations, and provide feedback on the food. The system utilizes Google's Natural Language API for feedback analysis.

![C4P2-SystemContext drawio](https://github.com/Yorbre25/P2SOA_MY_RESTaurant/assets/62673860/d0fb6e90-b051-466d-b697-785648e0c452)

Each functionality is an independent service, these are Google Cloud Functions that are called by the backend when a request needs to be made. Communication occurs asynchronously via HTTP.
The diagram illustrates the system's structure.

![C4P2-Containers drawio](https://github.com/Yorbre25/P2SOA_MY_RESTaurant/assets/62673860/82c4ba01-74a8-4986-8335-584fb6d338c5)

## Service-Oriented Architecture
The service-oriented architecture focuses on independent and autonomous components. Each service is designed to perform specific functions and can communicate with each other to fulfill broader tasks.

Being independent and autonomous, each service is encapsulated within modules where it can be developed, tested, maintained, and deployed independently. In large-scale applications where multiple development teams work, this facilitates development.

Furthermore, modularity and independence enable code reuse. Services can be used by multiple applications and processes within an organization, reducing duplicated efforts and promoting efficiency in software development.