- [Login](#login)
- [Register](#register)
- [Password Recovery](#password-recovery)
- [Dashboard](#dashboard)
- [Room Booking](#room-booking)
- [Place Booking](#place-booking)
- [Hardware Booking](#hardware-booking)
- [Account Management](#account-management)
  - [Import CSV](#import-csv)
  - [Add](#add)
  - [Edit](#edit)
- [Room Management](#room-management)
  - [Add](#add-1)
  - [Edit](#edit-1)
- [Hardware Management](#hardware-management)
  - [Add](#add-2)
  - [Edit](#edit-2)
- [Hardware Booking Management](#hardware-booking-management)

## Login
For a user to login, email and password are needed. The login is handled by the appwrite instance itself. If the user forgot his password a button can be clicked to initiate the recovery process. In addition, the user can initiate a registration via click on the "register" button.

## Register
When a user creates an account, a unique code is generated for that account. This code is encrypted within a JSON Web Token (JWT) and signed using a randomly generated 64-character key. The code generation occurs either through the routeImportCSV or the routeCreateAccount route within the Account Management function.

Before this process, the Cloud Function is triggered by an Admin or a PhD user from the dedicated pages. In this function, the user is already added to the authentication function of Appwrite and the User Collection.

The user's information is stored within both the authentication object and the User Collection. Subsequently, the generated code is sent via email to the newly created user. This email is generated using the EJS template engine, which is triggered within a Node.js Cloud Function. The email contains a link, and when the user clicks on this link, they are redirected to the registration page.

The JWT includes the user's first name, last name, email address, role, and user ID. On the registration page, these attributes are decoded within the mounted attribute and populated into the form. The user then has the opportunity to modify their data before finalizing the registration process.

Once the user completes the registration, the Register Cloud Function is invoked. Unlike the AccountManagement Cloud Function, this function is publicly accessible, allowing users to complete their registration without being logged into Appwrite. The function checks for any modified fields and updates the database accordingly. Additionally, since the user has verified their email by clicking the link in the email, the system considers the email as validated. This status is then updated in the authentication storage of Appwrite.

## Password Recovery
A password recovery starts by entering the user email on the respective `/forgot-password` view, so that a recovery email can be sent. The email contains a link which will lead to the `/password-recovery` view where the password then can be changed and confirmed.\
The recovery process is handled by the appwrite instance itself.

## Dashboard
The dashboard contains conducted bookings sorted by the booking's start time in ascending order and grouped in respective cards.\
In each booking card contains either all room/place/hardware bookings. If a user holds the _student_ role, room bookings will not be possible. Thus, the room booking table will not be shown. On the other hand the _student_ can see his remaining time quota in the place booking card.\
On the dashboard each booking can be deleted. Furthermore, it can be navigated to each booking site via button.

## Room Booking

Room bookings are made through the `/room-booking` view, where users can search for and select available rooms for a specified time period. After choosing the desired time slots, the user confirms the booking by clicking the booking button.

Upon booking, a new entry is created in the room booking collection. Simultaneously, each individual place within the room is reserved with a `booking_type = "room"`, extending the place booking collection with new entries that represent each place, its time slot, and the booking type. These place bookings are linked to the room booking entry via a relationship attribute.

The system checks for any conflicting bookings in the selected time slots for these places. If conflicts are found (for places with a `booking_type != "room"`), those bookings are either adjusted (by modifying the start or end time) or deleted. Affected users are notified via email with details of the changes.

Additionally, the user who made the room booking receives a confirmation email with details of the reserved time slots.



## Place Booking
When booking a place, all user roles can initiate the process. A search function is available, allowing users to filter the displayed places. Users can filter by place number, start date, and end date for the desired booking period. Additionally, features such as a desk lamp can be used as filters. The search can be executed for all three filtering criteria combined using a search button. The filtering method ensures that only places available during the selected period are shown.

Regardless of the filtered results, the last three booked places are also displayed, sorted by booking date.

Each place is listed in a table that includes the room in which the place is located, the place number, and its features. There is also a button that opens the booking overlay. Within this overlay, users can select time slots by clicking on them and then proceed to book. The selected time slots are grouped into blocks for booking. A cloud function is triggered to finalize the booking. After booking, the user is presented with a summary of their bookings in a table. Additionally, an email is sent containing the booking details.

When selecting time slots, only available slots can be booked. If a slot has been booked by someone with insufficient time quota, it is marked as reserved. Reserved bookings can be overbooked.


## Hardware Booking

Hardware bookings are made through the `/hardware-booking` view, where users can search for available hardware items based on type, availability, and booking duration. Users can select the desired hardware and specify the booking start and end times. By choosing a different start time in the search bar, users can change the start date of a booking.

Once the booking is confirmed, an entry is created in the hardware booking collection, which includes details such as the hardware ID, user ID, and booking duration. The system ensures that the selected hardware is not already booked for the specified time period.

If the booking is successful, the user receives a confirmation email with the booking details. Additionally, the system updates the hardware's availability status to reflect the new booking.

Users can view, modify, or cancel their hardware bookings through the `/dashboard` view. Any changes to the booking are validated to prevent conflicts with other bookings. Notifications are sent to the user in case of any updates or cancellations.

## Account Management
Managing the users can be done on the /accountmanagement view where all users are listed.
This enables administrators to oversee user accounts efficiently. Admins can create, edit, delete, and import user accounts as needed. The system provides a searchable list of all user accounts, allowing quick access and management.

Admins can search for users by name, manually add new accounts, modify existing user details, or delete accounts with a confirmation step to prevent accidental removals. Additionally, bulk user creation is supported through CSV file imports, streamlining the onboarding process.

### Import CSV
For bulk user creation, the admin can upload a CSV file containing user information. After selecting the file, the admin maps CSV columns to the corresponding user attributes. Once the mapping is confirmed, the system processes the file, creating new user accounts accordingly. After the import is completed, the admin receives a summary detailing the number of successfully created accounts and any errors encountered during the process.

### Add
When creating a new account, the admin opens the "Create Account" overlay and fills in the required fields, including the user's first name, last name, email, and assigned role. Upon submitting the form, the system validates the input and generates the account. The admin then receives immediate feedback on whether the process was successful or if any errors need to be addressed.

### Edit
To update user details, the admin selects a user and opens the "Edit User" overlay. The form is pre-populated with the current user information, allowing modifications such as name, email, role, and time quota. After submitting the changes, the system updates the user record and provides confirmation of the successful update.

## Room Management
Managing the rooms and places can be done on the /roommanagement view where all rooms and places are listed.
The Room Management feature allows administrators to oversee rooms and their associated places. Admins can view, edit, activate/deactivate, and delete rooms as needed. The system dynamically fetches and displays rooms and places from the database, ensuring real-time updates.

Admins can also update room descriptions, add new places to existing rooms, and toggle the status of rooms and places to manage availability effectively. When a room or place is deactivated, it is no longer available for booking.

### Add 
#### Room
To create a new room, the admin opens the "Add Room" overlay and enters relevant details, including room capacity, building name, room number, and a description. The system validates the input, ensuring all required fields are completed correctly. Additionally, a check prevents duplicate room entries. Once the room is successfully created, it is added to the database. Admins also have the option to cancel the operation without saving changes.

#### Place
When adding a new place, the admin selects an existing room and provides a unique place ID, along with features and a description. A validation check ensures that the place ID is unique and positive. Users can select features from a predefined list to customize the place attributes. Once the place is created, it is stored in the database. The operation can be canceled if needed, closing the overlay without saving changes.

### Edit
#### Place
To modify an existing place, the admin opens the "Edit Place" overlay, where the current details are pre-populated. Changes can be made to the room assignment, place ID, features, and description. The system enforces uniqueness and validity for the updated place ID. After submission, the database is updated with the new details. Admins can also cancel the operation without applying changes.

## Hardware Management
Managing the hardware can be done on the /hardwaremanagement view where all hardware are listed.
This allows admins to manage hardware inventory efficiently. Admins can view all hardware items, search for specific items by name or category, and toggle the status of hardware between active and inactive. Additionally, hardware items can be deleted, but a confirmation prompt ensures that accidental deletions are avoided.

### Add
To add new hardware, admins can open the hardware addition overlay. Within this overlay, they are required to fill in relevant details, including the hardware name, stock number, and category. Additionally, users must assign a storage location by specifying the room number and shelf slot. Once all details are provided, the hardware entry is submitted, and the new hardware item is added to the database.

### Edit
Admins can modify existing hardware entries by opening the hardware editing overlay. The form within this overlay is pre-populated with the current details of the selected hardware item. Users can update the hardware’s name, category, stock number, or storage location as needed. After making changes, the updated hardware entry is submitted, ensuring that the latest information is stored in the database.

## Hardware Booking Management
Managing the hardware bookings can be done on the `/hardware-booking-management` view where all hardware bookings are listed. Hardware bookings which will take place on a date in the future will be listed as _scheduled_, the ones that are already over are listed as _returned_ and the ones that had already started are listed as _booked_. In this view it is possible to delete hardware bookings as well as adjusting the state of the hardware (`scheduled`, `returned`, `booked`). 
If a booking with hardware state _booked_ is changed, the booking listed will be changed to _returned_ and the booking duration will be adjusted to the "date of status change". If the booking is rechanged to _booked_, the duration will be adjusted to its maximum booking duration (the `max_booking_time` attribute of the hardware collection). 
