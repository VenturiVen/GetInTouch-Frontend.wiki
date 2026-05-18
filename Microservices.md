In the frontend, microservices are split into different directories inside their respective layers, as per our layered architecture. So, their UI component will be inside the UI layer, their service logic inside the service layer, and so on. 

***

# Identity and Auth
## Purpose
The purpose of this microservice is to allow users to register their details to our database in order to allow them to login with their credentials (email and password). Logging in will authenticate the user and generate a token for the user session. 

Users can register as one of the following identities: student, staff, and admin. Then, when they are logged in as a user with one of those identities, they gain permissions based on their role. The role is stored in the generated user token, so the frontend can check and validate the user's permissions.

## Service

## UI

## Repo

***

# Staff Directory
## Purpose
The purpose of this microservice is to allow users registered as staff to be indexed and searched for by other users in order to make them easier to find.

## Service

## UI

## Repo

***

# Scheduling & Availability
## Purpose
The purpose of this microservice is to allow users to interact with and manage 'slots'. Staff can create time slots which will then be advertised as available via their schedule, then students can look at this schedule are able to see when the member of staff is available.

## Service

## UI

## Repo

***

# Booking
## Purpose
The purpose of this microservice is to allow users to manage, interact, and book time slots.

## Service

## UI

## Repo

***

# Messaging
## Purpose
The purpose of this microservice is to allow users to send messages to eachother. This can be done between staff and users who have booked a time slot with that staff by clicking 'message' on that time slot.

## Service

## UI

## Repo