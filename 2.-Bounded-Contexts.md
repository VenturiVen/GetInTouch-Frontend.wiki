# Frontend Architecture

In the frontend, bounded contexts are split into different directories inside their respective layers, as per our layered architecture. So, their UI component will be inside the UI layer, their service logic inside the service layer, and so on.

---

# Identity and Auth

## Purpose

The purpose of this bounded context is to allow users to register their details to our database in order to allow them to login with their credentials (email and password). Logging in will authenticate the user and generate a token for the user session.

Users can register as one of the following identities: student, staff, and admin. Then, when they are logged in as a user with one of those identities, they gain permissions based on their role. The role is stored in the generated user token, so the frontend can check and validate the user's permissions.

## Classes

| Path | Description |
|---|---|
| `src/service/auth` | Contains user hook used to handle user related actions such as logins and registration easily. Dispatches to user thunks located in `src/Ui/state`. |
| `src/ui/state` | Contains asynchronous thunks used to handle user actions such as logins and registrations, along with a user slice that stores the user and the user actions' states. |
| `src/ui/pages/Register` | Takes user's email, password, and other user info via input fields. Checks for valid formatting (e.g., if email follows email format). Then passes the inputted details to `src/service/auth`. |
| `src/UI/pages/Login` | Takes user's inputted email and password via input fields. Checks for valid formatting (e.g., if email follows email format). Then passes the inputted details to `src/service/auth`. |
| `src/repo/auth` | Takes user credentials in order call backend endpoints needed for user actions, and returns the returned payload data. |

---

# Staff Directory

## Purpose

The purpose of this bounded context is to allow users registered as staff to be indexed and searched for by other users in order to make them easier to find.

## Classes

| Path | Description |
|---|---|
| `src/ui/components/StaffAvailabilityModal` | Displays a staff user's available time slots. |
| `src/ui/components/StaffCard` | UI for displaying a staff user's details. |

---

# Scheduling & Availability

## Purpose

The purpose of this bounded context is to allow users to interact with and manage 'slots'. Staff can create time slots which will then be advertised as available via their schedule, then students can look at this schedule are able to see when the member of staff is available.

## Classes

| Path | Description |
|---|---|
| `src/ui/components/CreateSlotModal` | Fields for creating slots. |
| `src/ui/components/EditSlotModal` | Fields for editing existing slots. |
| `src/ui/components/SlotCard` | UI component displaying slot details. |

---

# Booking

## Purpose

The purpose of this bounded context is to allow users to manage, interact, and book time slots.

## Classes

| Path | Description |
|---|---|
| `src/service/booking` | Contains booking slice. |
| `src/ui/components/BookingModal` | UI for allowing users to book a slot. |
| `src/ui/components/BookedSlotCard` | UI for displaying a booked slot and its information. |

---

# Messaging

## Purpose

The purpose of this bounded context is to allow users to send messages to eachother. This can be done between staff and users who have booked a time slot with that staff by clicking 'message' on that time slot.

## Classes

| Path | Description |
|---|---|
| `src/ui/pages/Messages` | Displays user's received and sent messages, along with an input field for typing a message to send. Handles API calls for fetching messages. |