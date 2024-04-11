# General Security
## HTTPS
Different services were implemented through Google Cloud Functions, which are accessible via TCP/IP. Due to these and the fact that data is transmitted, although not high-risk, it is prudent to have an HTTPS connection to prevent data interception.

## Authentication
### Authentication for service editing
Regarding the editing, deletion, or updating of Cloud Functions and different services within the Google project, managing access with a high degree of security is required, as compromising this access could lead to data loss or unwanted deletion of resources. In this case, Identity and Access Management (IAM) is used, which, through the management of Roles and organizational policies, can assign each project member the minimum required access permissions. This is an example of a measure taken, where only the necessary roles for each member's work were assigned.

### Authentication for service requests
In this case, one can analyze the type of information provided by the different services:
* Restaurant menu information
* Food recommendations
* Appointment time recommendation
* Sentiment analysis
It can be noted that none of these represent critical information and particularly it can even be advantageous for the business that they can be accessed without authentication, as it would facilitate integration with external services such as food apps or other types if desired.

An exception is the specialized API for sentiment access, which, while not directly revealing fundamental information, can at least indirectly expose information that could be used to generate its own training data set. Because of this, in addition to the service's own needs, this service must be accessed via token, this will be discussed more extensively below.

# Security in each service
## Sentiment-Analysis model
this corresponds to an API which allows access to the use of the trained sentiment analysis model. As explained earlier, this requires an access token, therefore the service that is going to use it requires this token to access, as such it is fundamental to provide secure access and use of said token, in order that unwanted users do not gain access. For this, Google Cloud Secret Manager is used, which allows the storage of passwords and tokens for use by other services in the same Cloud project without compromising the system's security by exposing the token.

## Sentiment-Analysis API
It consists of an entry point for the previously described model. This integrates the use of the mentioned token. In addition to managing error codes to avoid both methods and unexpected formats. As for access to the API itself, it is available for public access without authorization since it does not deliver fundamental information nor does it make any modification. In the future, planning to update the dataset with new reviews, it may be necessary to be updated, including some access mechanism in such a way that only customers who have attended the restaurant can add new reviews, for example, given the type of access a one-time use access code or token might be indicated.

## Menu API
This API is available to provide, in list form, the different items available on the menu. As can be deduced, this does not consist of critical information, since a restaurant's menu is generally public and is even often posted on various social networks so that customers can request it. For the above and anticipating the use of this API for some external service that desires it, in this case, requests are allowed without authorization to the API, as well as no regulation of origins.

## Backend
The backend enables the system to conceal all services, microservices, URL directions, and types of methods used for business logic. Additionally, it intercepts all information provided to the frontend, (responses with data and error messages), translating them to prevent any unnecessary information from being leaked to the client.

# Scalability
A highly decoupled system, like the one described, facilitates scaling individual components rather than the entire system. For instance, suppose there arises a future need for increased access to the recommendation function. By hosting this function as a Google Cloud Function, it becomes feasible to scale it independently to meet demand without necessitating scaling for the entire restaurant system. This approach proves to be more cost-effective and resource-efficient, as it optimizes scalability efforts and resources allocation

## Google Cloud Functions and Scalability
The use of serverless architecture with Google Cloud Functions enables automatic scaling based on incoming traffic, ensuring seamless performance and responsiveness even during peak usage periods. Additionally, this modular design enhances agility and facilitates updates or changes to specific functionalities without affecting other parts of the system, thereby promoting easier maintenance and development.

Google Cloud Functions are seamlessly integrated with Google Cloud services, such as Cloud Pub/Sub, Cloud Storage, and Cloud Firestore. This integration facilitates the development of larger and more complex applications with minimal friction.