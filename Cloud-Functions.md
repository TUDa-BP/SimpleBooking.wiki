- [Accountmanagement](#accountmanagement)
- [Delete Bookings](#delete-bookings)
- [Delete User](#delete-user)
- [Fix Bookings](#fix-bookings)
- [Hardware Booking](#hardware-booking)
- [Hardware Management](#hardware-management)
- [Place Booking](#place-booking)
- [Place Utilization](#place-utilization)
- [Register](#register)
- [Reset Time Quota](#reset-time-quota)
- [Room Booking](#room-booking)
- [Room Management](#room-management)
- [Storage Location](#storage-location)
- [Update Hardware Availability](#update-hardware-availability)
- [User Booking Management](#user-booking-management)

#### Variables To Set
The following variables are called as process env variables in the respective cloud functions. 
You will find a list of the env variables that need to be set in the respective section.
**_Please consider that these variables must be set in appwrite for the cloud functions to work._**\
**_Additionally, check the config file of the cloud functions. They might contain domain names that need to be adjusted!_**
| process env | description |
| --- | --- |
| `DB_ID` | The ID of the database. |
| `USER_ID` | The ID of the user collection. |
| `PLACE_ID` | The ID of the place collection. |
| `ROOM_ID`| The ID of the room collection. |
| `FEATURE_ID` | The ID of the feature collection. |
| `PLACEBOOKING_ID` | The ID of the place booking collection. |
|`ROOMBOOKING_ID` | The ID of the room booking collection. |
|`HW_ID`| The ID of the hardware collection. |
|`STORAGELOCATION_ID`| The ID of the storage location collection. |
|`HWBOOKING_ID`| The ID of the hardware booking collection. |
| `TIMEQUOTA_ID` | The ID of the time quota colletion. |
| `TIMEQUOTA_DOC_ID`| The ID of the document in the time quota collection. |
|`ICAL_BUCKET`| The bucket's ID. | 
---

## Accountmanagement

The *Account Management Function* is responsible for creating, modifying, and deleting user accounts. It provides an interface for managing accounts efficiently, ensuring that users can be added, updated, or removed as needed.  

#### Env Variables

- `DB_ID`
- `USER_ID`
- `TIMEQUOTA_ID`
- `TIMEQUOTA_DOC_ID`

#### Features  

- **Create Accounts:** Accounts can be created manually or via CSV file import.  
- **Modify Accounts:** Existing accounts can be updated with new information.  
- **Delete Accounts:** Unnecessary accounts can be removed from the system.  

#### Import-CSV

An example of the JSON payload for creating an account:
```json
{
    "course": [
        {
            "Name": "Maximilian Mustermann",
            "Email": "maxi.mustermann1@example.com",
        },
        {
            "Name": "Maximilian Mustermann",
            "Email": "maxi.mustermann2@example.com",
        },
    ],
    "attributes": {
        "Name": "first and last_name",
        "Email": "email"
    }
}
```

##### `attributes` Object  

The `attributes` object defines how the fields in the `course` array should be interpreted. It maps each field in the `course` objects to a specific type of information, ensuring that data is correctly categorized and processed.  

- Purpose  
By using `attributes`, we can determine whether a field represents an email address, a first name, a last name, or a full name (first and last name combined). This makes data handling more flexible and adaptable to different input formats.  

- Possible Values  

- **`email`**: Specifies that the field contains an email address.  
- **`first_name`**: Represents a person’s first name.  
- **`last_name`**: Represents a person’s last name.  
- **`first and last_name`**: Indicates that the field contains both the first and last name together in a single string.

##### `course` Array

The `course` attribute is an array containing multiple objects. Each object represents an individual participant and includes specific details about them, such as their name and email address. 


#### Create Account

An example of the JSON payload for creating an account:
```json
{
	"first_name": "Maximalian",
	"last_name": "Mustermann",
	"role": "student",
	"email" : "test@example.com"
}
```
All fields are required for creating an account.

#### Delete Account

An example of the JSON payload for creating an account:
```json
{
	"userId": "USERID"
}
```
All fields are required for creating an account.
#### Update Account

An example of the JSON payload for creating an account:
```json
{
	"userId" : "USERID",
	"email" : "test@example.com"
}
```
Here the `userId` is the unique identifier of the user account that needs to be updated. Other fields can be specified as needed for the update.

#### Available API Routes  

The following routes are available for interacting with the *Account Management Function*:  

- `POST /importcsv` – Import multiple accounts from a CSV file.  
- `POST /createaccount` – Manually create a new account.  
- `POST /deleteaccount` – Remove an existing account.  
- `POST /updateaccount` – Update account details.  

These functions ensure a streamlined and efficient way to manage user accounts within the system. 

## Delete Bookings
The **DeleteBookings** cloud function handles bookings that expired by one year. For this, the cloud function is scheduled for each day at 12:00 AM and will be executed without any trigger by users.

This function deletes room, space, and hardware bookings if their *end time* is on or before the same date one year ago.

#### Env Variables

- `DB_ID`
- `HWBOOKING_ID`
- `ROOMBOOKING_ID`
- `PLACEBOOKING_ID`

## Delete User
The **DeleteUser** cloud function is implemented to delete inactive users.  For this purpose the schedule is set to 12:00 AM, on day 1 of every month such that the function is executed without any explicit trigger by the user.

Users who did not log into the website for **2 years or longer** or whose accounts were created 2 years ago but **never accessed** will be deleted by deleting the user from the Auth and the User database, respectively. \
In case of existing bookings conducted by the user, the user's bookings will be deleted.

#### Env Variables

- `DB_ID`
- `USER_ID`
- `HWBOOKING_ID`
- `ROOMBOOKING_ID`
- `PLACEBOOKING_ID`

## Fix Bookings
The **FixBookings** cloud function manages place bookings for users with the **student** role. Bookings marked as **"reserved"** will be updated to **"fix"** if their *start time* is within the next 24 hours.

The function is scheduled to run every 30 minutes, checking the start time of all reserved bookings within the next 24 hours from the execution time, up until the following 30-minute mark.  
After execution, previous bookings made by students with the type "reserved" are updated to "fix", while bookings made with time quota are still saved as "blocked".

#### Env Variables

- `DB_ID`
- `PLACEBOOKING_ID`

## Hardware Booking
The **HardwareBooking** cloud function provides the functionality for hardware booking. The core functionality to check for correct input and sanitize the booking date. After that, a new hardware booking is created in the database. This is necessary to ensure that other cloud functions and view pages display the data correctly. Note that errors may occur if cloud functions are running on a server while you are running the software locally. This can happen when the local time differs from the server time (with respect to the time zone). The payload for the actual booking mechanism is generated in `stores/hardwareBooking.ts`. For safety reasons, we have implemented sanity checks to prevent malicious executions.

An example of the JSON payload:
```json
    {
      "hardwareID": "hardwareID",
      "startTime": "startTime", 
      "userID": "userID", 
      "hardware_eligibility": "hardwareEligibilityOfUser"
    }
```

#### Env Variables

- `DB_ID`
- `USER_ID`
- `HW_ID`
- `HWBOOKING_ID`

### Booking Validation

To ensure the integrity of the booking process, the function performs several validation checks:

- It verifies that bookings do not overlap with existing reservations.
- It ensures that bookings are scheduled for future time slots.
- It prevents bookings if a user is not eligible for hardware bookings.

### Email Notifications

- The **booking user** receives an email confirmation.
- Email notifications are rendered using the **EJS template engine**.


#### Available API Routes  

The following routes are available for interacting with the *Hardware Booking Function*:  

- `POST /bookhardware` - Book a hardware for its specific max. duration.

These functions ensure a streamlined and efficient way to manage hardware within the system. 

## Hardware Management

The **HardwareManagement** cloud function is responsible for handling the status/deletion of hardware and all the related information. It provides routes named `\delete-hardware` and `\toggle-hardware`, where the admin must submit a JSON payload containing the **Hardware Document ID**. In addition, it checks and handles the status of the hardware every day independant of triggers by the user.

If hardware is deleted or the "deactivated" status of a hardware is set to true all related bookings are deleted and the affected users are modfied via email.

#### Env Variables

- `DB_ID`
- `USER_ID`
- `HW_ID`
- `HWBOOKING_ID`

#### Features  

- **Modify Hardware Status:** Hardware can be deactivated or activated to appear on the booking page.
- **Delete Hardware:** Existing hardware can be deleted from the systsem.

### Toggle or Delete Hardware

An example of the JSON payload:

```json
{
    "hwId": "hardwareID"
}
```
All fields are required for creating an account.

### Check Hardware Status

The check of each hardware status is scheduled for every day at 12:00 AM and executed without any trigger from a user. If there is hardware whose status of the "deactivated" attribute is true, all related bookings are deleted within the execution of the cloud function.

### Email Notifications

- Users affected by a **disabling** or **deletion** are notified via email.
- Email notifications are rendered using the **EJS template engine**.

#### Available API Routes  

The following routes are available for interacting with the *Hardware Management Function*:  

- `POST /toggle-hardware` – Toggle the hardware deactivation attribute to "deactivated".  
- `POST /delete-hardware` – Delete a hardware from the database.

These functions ensure a streamlined and efficient way to manage hardware within the system. 

## Place Booking

The **PlaceBooking** cloud function is responsible for handling bookings. It provides a route named `\bookplace`, where users must submit a JSON payload containing the **User Document ID**, **Place Document ID**, and **time slots**.

an example of the JSON payload:

```json
{
	"userID": "userID",
	"placeID": "placeID",
	"slots": [
        {
            "start_time": "2025-02-10T07:00:00.000Z",
            "end_time": "2025-02-10T12:00:00.000Z"
        },
        {
            "start_time": "2025-02-10T13:00:00.000Z",
            "end_time": "2025-02-10T18:00:00.000Z"
        }
    ]
}

```

#### Env Variables

- `DB_ID`
- `USER_ID`
- `PLACE_ID`
- `PLACEBOOKING_ID`
- `ICAL_BUCKET`

### Booking Validation

To ensure the integrity of the booking process, the function performs several validation checks:

- It verifies that bookings do not overlap with existing reservations.
- It ensures that bookings are scheduled for future time slots.
- It prevents overwriting non-reserved existing bookings.

Once validation is complete, the function differentiates between **Admins/PhD users** and **Students** when processing the booking. This distinction allows role-specific handling and enables future customization.

### Role-Based Booking Rules

- **Students** have a limited time quota stored in their **user store**. The function checks whether the requested booking exceeds this quota.
- This check is performed individually for each slot. However, it is assumed that the client-side application already consolidates multiple slots into a single request to minimize processing overhead.

### Email Notifications

- The **booking user** receives an email confirmation.
- Users affected by an **overbooking situation** are also notified via email.
- Email notifications are rendered using the **EJS template engine**.

## Place Utilization
The **PlaceUtilization** function is designed so that it cannot be called externally but is automatically triggered at a specific time each day.  

This function counts the bookings for the upcoming week and divides them by the interval time. From this, the **utilization** is calculated and assigned to the respective place. 

#### Env Variables

- `DB_ID`
- `USER_ID`
- `PLACE_ID`
- `PLACEBOOKING_ID`


## Register
The registration Cloud Function is used to complete the user’s registration. Once the user has finished the registration process, they can call this Cloud Function from the email to activate their account. They also have the option to update their user information during this process. Once activated, the email is also marked as verified in Appwrite.

#### Env Variables

- `DB_ID`
- `USER_ID`

## Reset Time Quota

The **ResetTimeQuota** cloud function handles the reset of the **time quota** attribute of users holding the role **"student"** to its maximum value, which can be found in the "maxTimeQuota" attribute. Its execution is scheduled for 12:00 AM, on day 1 of every month.

#### Env Variables

- `DB_ID`
- `USER_ID`

## Room Booking

The **RoomBooking** cloud function is responsible for handling room bookings. It provides a route named `\bookroom`, where users must submit a JSON payload containing the **User Document ID**, **Room Document ID**, and **time slots**.

an example of the JSON payload:

```json
{
	"userId": "userID",
	"roomId": "roomID",
	"slots": [
        {
            "start_time": "2025-02-10T07:00:00.000Z",
            "end_time": "2025-02-10T12:00:00.000Z"
        },
        {
            "start_time": "2025-02-10T13:00:00.000Z",
            "end_time": "2025-02-10T18:00:00.000Z"
        }
    ]
}

```

#### Env Variables

- `DB_ID`
- `USER_ID`
- `PLACE_ID`
- `ROOM_ID`
- `ROOMBOOKING_ID`
- `PLACEBOOKING_ID`

### Booking Validation

To ensure the integrity of the booking process, the function performs several validation checks:

- It verifies that bookings do not overlap with existing reservations.
- It ensures that bookings are scheduled for future time slots.
- It prevents overwriting existing bookings.

Once validation is complete, the function checkes if there are place bookings which overlapp with the room booking to be conducted.

### Room Bookings with Respect to Place Bookings

- Place bookings that already exist in the selected slot of the room booking will be **overbooked** by the room booking
- The respective place bookings will be updated/deleted and saved for the latter emailing process.

### Email Notifications

- The **booking user** receives an email confirmation.
- Users affected by an **"overbooking" situation** are also notified via email.
- Email notifications are rendered using the **EJS template engine**.

## Room Management

The **RoomManagement** cloud function is responsible for the handling of a room/place deletion or toggle of its deactivation attribute. It provides routes named `\toggle-room`, `\toggle-place`, `\delete-room`, and `\delete-place`, where the user must submit a JSON payload containing the different data for each case.. In addition, it checks the availability status of a room/place independent of triggers from the user.

#### Env Variables

- `DB_ID`
- `USER_ID`
- `PLACE_ID`
- `ROOM_ID`
- `ROOMBOOKING_ID`
- `PLACEBOOKING_ID`

#### Features  

- **Disable Room:** Existing room can be disabled.
- **Disable Place:** Existing place can be disabled.
- **Delete Room:** Existing room can be deleted from the systsem.
- **Delete Place:** Existing place can be deleted from the systsem.

### Delete & Toggle Room

An example of the JSON payload:

```json
{
    "placeIds" : "List place IDs in the room",
    "roomId" : "roomID",
}
```
All fields are required for creating an account.

### Delete & Toggle Place

An example of the JSON payload:

```json
{
    "placeId" : "placeID",
}
```
All fields are required for creating an account.

#### Available API Routes  

The following routes are available for interacting with the *User Booking Management Function*:  

- `POST /delete-room` – Delete a room from the database.
- `POST /delete-place` – Delete a place from the database.
- `POST /toggle-room` – Sets the deactivated attribute of the room and all the related places to true.
- `POST /roggle-place` –Sets the deactivated attribute of the place to true.

These functions ensure a streamlined and efficient way to manage booking deletions within the system. 

### Email Notifications

- Users affected by a **deactivation** or **deletion** are notified via email.
- Email notifications are rendered using the **EJS template engine**.

## Storage Location
The StorageLocation cloud function deletes all storage locations that are not in use from the database. It runs every three months.

#### Env Variables

- `DB_ID`
- `STORAGELOCATION_ID`

## Update Hardware Availability

The **UpdateHardwareAvailability** cloud function sets the **is available** attribute of hardware to *false* if a booking exists on the execution day. It runs daily at 12:00 AM.

#### Env Variables

- `DB_ID`
- `HW_ID`
- `HWBOOKING_ID`

## User Booking Management

The **UserBookingManagement** cloud function is responsible for handling the deletion of bookings related to a specific user. It provides routes named `\delete-room-booking`, `\delete-place-booking`, and `\delete-hardware-booking`, where the user must submit a JSON payload containing the different data for each case.

#### Env Variables

- `DB_ID`
- `USER_ID`
- `ROOMBOOKING_ID`
- `PLACEBOOKING_ID`
- `HWBOOKING_ID`

#### Features  

- **Delete Room Booking:** Existing room bookings specific to a user can be deleted from the systsem.
- **Delete Place Booking:** Existing place bookings specific to a user can be deleted from the systsem.
- **Delete Hardware Booking:** Existing hardware bookings specific to a user can be deleted from the systsem.


### Delete Room & Hardware Booking

An example of the JSON payload:

```json
{
    "bookingId" : "bookingID",
}
```
All fields are required for creating an account.

### Delete Place Booking

An example of the JSON payload:

```json
{
    "bookingId" : "bookingID",
    "bookingType": "bookingType",
    "userId" : "userID",
    "userRole" : "userRole",
    "userTimeQuota" : "userTimeQuota",
    "maxTimeQuota" : "maxTimeQuotaValue"
}
```
All fields are required for creating an account.

#### Available API Routes  

The following routes are available for interacting with the *User Booking Management Function*:  

- `POST /delete-room-booking` – Delete a room booking from the database.
- `POST /delete-place-booking` – Delete a place booking from the database.
- `POST /delete-hardware-booking` – Delete a hardware booking from the database.

These functions ensure a streamlined and efficient way to manage booking deletions within the system. 