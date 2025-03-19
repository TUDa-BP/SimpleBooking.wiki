# Content
- [File & Folder Structure](#file--folder-structure)
- [Env Variables](#env-variables)

## File & Folder Structure

The file structure can be reviewed in the following file.
- `functions`: contains the cloud functions implemented for the appwrite instance.
- `src`: contains the frontend developpement.
    - `assets`: contains used images
    - `components`: contains the components used for the views
    - `router`: contains the router & its guard
    - `store`: contains the pinia stores
    - `style`: contains the stylings used for the website
    - `views`: contains the main views of the website
``` sh
SimpleRoomBookingTool
|   
+---functions
|   +---AccountManagement
|   |           
|   +---DeleteBookings
|   |           
|   +---DeleteUser
|   |           
|   +---FixBookings
|   |           
|   +---HardwareBooking
|   |           
|   +---HardwareManagement
|   |           
|   +---PlaceBooking
|   |           
|   +---PlaceUtilization
|   |           
|   +---Register
|   |           
|   +---ResetTimeQuota
|   |           
|   +---RoomBooking
|   |           
|   +---RoomManagement
|   |           
|   +---StorageLocation
|   |           
|   +---UpdateHardwareAvailability
|   |           
|   \---UserBookingManagement
|        
+---public
|       
+---src
     |   
     +---assets
     |       
     +---components
     |      Alert.vue
     |      CalendarPlacebooking.vue
     |      Dropdown.vue
     |      FeatureButton.vue
     |      FeatureContainer.vue
     |      FeaturesSearchPlacebooking.vue
     |      Overlay.vue
     |      PlaceBookingInformation.vue
     |      PlaceBookingSearchPlaceID.vue
     |      PlaceBookingSlotButton.vue
     |      PlaceBookingTable.vue
     |      RoomBookingInformation.vue
     |      RoomSlotselectionContainer.vue
     |      Sidebar.vue
     |      SlotSelectionContainer.vue
     |      TimeQuotaDisplay.vue
     |           
     +---router
     |       
     +---store
     |      messages.ts
     |      feature.ts
     |      hardware.ts
     |      hardwareBooking.ts
     |      place.ts
     |      placeBooking.ts
     |      room.ts
     |      roomBooking.ts
     |      storageLocation.ts
     |      user.ts
     |           
     +---style
     |       
     \---views     
            Accountmanagement.vue
            AddHardware.vue
            AddPlace.vue
            AddRoom.vue
            CreateAccountmanually.vue
            Dashboard.vue
            EditHardware.vue
            EditPlace.vue
            EditUser.vue
            ForgotPassword.vue
            HardwareBooking.vue
            HardwareBookingManagement.vue
            Hardwaremanagement.vue
            ImportCurseList.vue
            Login.vue
            PlaceBooking.vue
            Register.vue
            ResetPassword.vue
            RoomBooking.vue
            Roommanagement.vue
            Settings.vue       

```

## Env Variables

| Key                                                          |  Description |Fix Value |
| ------------------------------------------------------------ |  ---- |--- |
| `VITE_CLOUDFUNCTION_REGISTER_ID`                           | The ID of the cloud function named "Register". This cloud function handles the registering process on the server side. | ✔️   |
| `VITE_CLOUDFUNCTION_ACCOUNTMANAGEMENT_ID`                  | The ID of the cloud function named "Accountmanagement". This cloud function handles the account management operations on the server side. | ✔️   |
| `VITE_CLOUDFUNCTION_PLACEBOOKING_ID`                       | The ID of the cloud function named "PlaceBooking". This cloud function performs the necessary place booking orperations on the server side. | ✔️   |
| `VITE_CLOUDFUNCTION_HARDWAREBOOKING_ID`                    | The ID of the cloud function named "HardwareBooking". This cloud function performs the necessary hardware booking orperations on the server side. | ✔️   |
| `VITE_CLOUDFUNCTION_ROOMBOOKING_ID`                        | The ID of the cloud function named "RoomBooking". This cloud function performs the necessary room booking orperations on the server side. | ✔️   |
| `VITE_CLOUDFUNCTION_USERBOOKINGMANAGEMENT_ID`              | The ID of the cloud function named "UserBookingManagement". This cloud function performs booking-related actions specific to one user which occur on the dashboard. | ✔️   |
| `VITE_CLOUDFUNCTION_ROOMMANAGEMENT_ID`                     | The ID of the cloud function named "RoomManagement". This cloud function performs actions related to the room management page. | ✔️   |
| `VITE_CLOUDFUNCTION_HWMANAGEMENT_ID`                       | The ID of the cloud function named "HardwareManagement". This cloud function performs actions related to the hardware management page. | ✔️   |
| `VITE_CLOUDFUNCTION_REGISTER_ENDPOINTREGISTER`             | The endpoint of the "Register" cloud function to classically register accounts. | ✔️   |
| `VITE_CLOUDFUNCTION_ACCOUNTMANAGEMENT_ENDPOINTIMPORTCSV`   | The endpoint of the "AccountManagement" cloud function to generate users from an importet csv file. | ✔️   |
| `VITE_CLOUDFUNCTION_ACCOUNTMANAGEMENT_ENDPOINTUPDATEACCOUNT` | The endpoint of the "AccountManagement" cloud function to handle the update of  an account. | ✔️   |
| `VITE_CLOUDFUNCTION_ACCOUNTMANAGEMENT_ENDPOINTDELETEACCOUNT` | The endpoint of the "AccountManagement" cloud function to handle the deletion of an account. | ✔️   |
| `VITE_CLOUDFUNCTION_ACCOUNTMANAGEMENT_ENDPOINTCREATEACCOUNT` | The endpoint of the "AccountManagement" cloud function to handle a manual account creation. | ✔️   |
| `VITE_CLOUDFUNCTION_PLACEBOOKING_ENDPOINTBOOKPLACE`        | The endpoint of the "PlaceBooking" cloud function to handle a place booking. | ✔️   |
| `VITE_CLOUDFUNCTION_HARDWAREBOOKING_ENDPOINTBOOKHARDWARE`  | The endpoint of the "HardwareBooking" cloud function to handle a hardware booking. | ✔️   |
| `VITE_CLOUDFUNCTION_USERBOOKINGMANAGEMENT_ENDPOINTDELETEPLACEBOOKING` | The endpoint of the "UserBookingManagment" cloud function to handle place booking deletions. | ✔️   |
| `VITE_CLOUDFUNCTION_USERBOOKINGMANAGEMENT_ENDPOINTDELETEHWBOOKING` | The endpoint of the "UserBookingManagment" cloud function to handle hardware booking deletions. | ✔️   |
| `VITE_CLOUDFUNCTION_USERBOOKINGMANAGEMENT_ENDPOINTDELETEROOMBOOKING` | The endpoint of the "UserBookingManagment" cloud function to handle room booking deletions. | ✔️   |
| `VITE_CLOUDFUNCTION_ROOMBOOKING_ENDPOINTBOOKROOM`          | The endpoint of the "RoomBooking" cloud function to handle room bookings. | ✔️   |
| `VITE_CLOUDFUNCTION_ROOMMANAGEMENT_ENDPOINTTOGGLEPLACE`    | The endpoint of the "RoomManagement" cloud function to handle the toggle of a place availability. | ✔️   |
| `VITE_CLOUDFUNCTION_ROOMMANAGEMENT_ENDPOINTTOGGLEROOM`     | The endpoint of the "RoomManagement" cloud function to handle the toggle of a room availability. | ✔️   |
| `VITE_CLOUDFUNCTION_ROOMMANAGEMENT_ENDPOINTDELETEPLACE`    | The endpoint of the "RoomManagement" cloud function to handle place deletions. | ✔️   |
| `VITE_CLOUDFUNCTION_ROOMMANAGEMENT_ENDPOINTDELETEROOM`     | The endpoint of the "RoomManagement" cloud function to handle room deletions. | ✔️   |
| `VITE_CLOUDFUNCTION_HWMANAGEMENT_ENDPOINTTOGGLEHW`    | The endpoint of the "RoomManagement" cloud function to handle the toggle of a hardware availability. | ✔️   |
| `VITE_CLOUDFUNCTION_HWMANAGEMENT_ENDPOINTDELETEHW`     | The endpoint of the "RoomManagement" cloud function to handle hardware deletions. | ✔️   |
| `VITE_RESET_LINK`                                           | The link of the password recovery processes' reset page. | ✔️   |
| `VITE_PUBLIC_URL`                                            | The public URL of the appwrite instance. | ❌   |
| `VITE_PROJECT_ID`                                            | The project ID of the appwrite project connected to the website. | ❌   |
| `VITE_DB_ID`                                                | The database ID of the appwrite database connected to the website. | ❌   |
| `VITE_DB_USER_ID`                                           | The ID of the user collection in appwrite. | ❌   |
| `VITE_DB_ROOMBOOKING_ID`                                    | The ID of the room booking collection in appwrite. | ❌   |
| `VITE_DB_PLACEBOOKING_ID`                                   | The ID of the place booking collection in appwrite. | ❌   |
| `VITE_DB_HWBOOKING_ID`                                      | The ID of the hardware booking collection in appwrite. | ❌   |
| `VITE_DB_PLACE_ID`                                          | The ID of the place collection in appwrite. | ❌   |
| `VIDE_DB_ROOM_ID`                                           | The ID of the room collection in appwrite. | ❌   |
| `VITE_DB_FEATURE_ID`                                        | The ID of the feature collection in appwrite. | ❌   |
| `VITE_DB_HW_ID`                                             | The ID of the hardware collection in appwrite. | ❌   |
| `VITE_DB_STORAGELOCATION_ID`                                | The ID of the storage location collection in appwrite. | ❌   |
| `VITE_DB_TIME_QUOTA_ID`                                     | The ID of the time quota collection in appwrite. | ❌   |
| `VITE_DB_TIME_QUOTA_DOC_ID`                                 | The ID of the time quota document in the time quota collection in appwrite. | ❌   |
| `VITE_STORAGE_USERELIGIBILITY_ID`                           | The ID of the storage for the hardware booking eligibility file in appwrite. | ❌   |
| `VITE_TIMESLOT_SIZE`                                        | The size of the bookins slots of room & place booking. | ❌   |
| `VITE_BEGIN_BOOKINGTIME`                                    | The earliest hour of a time slot for room & place bookings. | ❌   |
| `VITE_END_BOOKINGTIME`                                      | The latest hour of a time slot for room & place bookings. | ❌   |
