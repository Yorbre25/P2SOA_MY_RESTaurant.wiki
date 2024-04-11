
The program is divided into frontend, backend, and three separate functions in cloud functions: reservation system, recommendation, and feedback. These three main functions do not interact with each other but are accessed through the backend. The backend is responsible for making requests to the other functions, interpreting responses and errors, and sending the results to the frontend to be displayed to the user.

![Blank diagram](https://github.com/Yorbre25/P2SOA_MY_RESTaurant/assets/62673860/2be1fca8-d87d-434b-ba4d-5ef672eeab8e)

## Protocols and Standards.
For communication between system components, the HTTP protocol was employed. All requests were asynchronous, utilizing only the GET and POST methods. Additionally, the CORS mechanism was used to securely allow access to resources from another domain.