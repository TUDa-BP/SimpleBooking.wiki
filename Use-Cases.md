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


## Hardware Booking

Hardware bookings are made through the `/hardware-booking` view, where users can search for available hardware items based on type, availability, and booking duration. Users can select the desired hardware and specify the booking start and end times. By choosing a different start time in the search bar, users can change the start date of a booking.

Once the booking is confirmed, an entry is created in the hardware booking collection, which includes details such as the hardware ID, user ID, and booking duration. The system ensures that the selected hardware is not already booked for the specified time period.

If the booking is successful, the user receives a confirmation email with the booking details. Additionally, the system updates the hardware's availability status to reflect the new booking.

Users can view, modify, or cancel their hardware bookings through the `/dashboard` view. Any changes to the booking are validated to prevent conflicts with other bookings. Notifications are sent to the user in case of any updates or cancellations.

## Account Management

### Import CSV

### Add

### Edit

## Room Management

### Add

### Edit

## Hardware Management

### Add

### Edit

## Hardware Booking Management
Managing the hardware bookings can be done on the `/hardware-booking-management` view where all hardware bookings are listed. Hardware bookings which will take place on a date in the future will be listed as _scheduled_, the ones that are already over are listed as _returned_ and the ones that had already started are listed as _booked_. In this view it is possible to delete hardware bookings as well as adjusting the state of the hardware (`scheduled`, `returned`, `booked`). 
If a booking with hardware state _booked_ is changed, the booking listed will be changed to _returned_ and the booking duration will be adjusted to the "date of status change". If the booking is rechanged to _booked_, the duration will be adjusted to its maximum booking duration (the `max_booking_time` attribute of the hardware collection). 
