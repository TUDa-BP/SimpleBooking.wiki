- [General Overview](#general-overview)
- [User & Accounts](#user--accounts)
   <details>
    <summary><a href="#appwrite-auth">Appwrite-Auth</a></summary>
    
    - [Configurations](#configurations)
  </details>    
  <details>
    <summary><a href="#user">User</a></summary>
    
    - [Attributes](#attributes)  
    - [Permissions](#permissions)
  </details>
  <details>
    <summary><a href="#time-quota">Time Quota</a></summary>
    
    - [Attributes](#attributes-1)  
    - [Permissions](#permissions-1)
  </details>
- [Room & Place Bookings](#room--place-bookings)
  <details>
    <summary><a href="#place">Place</a></summary>
    
    - [Attributes](#attributes-2)  
    - [Permissions](#permissions-2)
  </details>
  <details>
    <summary><a href="#feature">Feature</a></summary>
    
    - [Attributes](#attributes-3)  
    - [Permissions](#permissions-3)
  </details>
  <details>
    <summary><a href="#room">Room</a></summary>
    
    - [Attributes](#attributes-4)  
    - [Permissions](#permissions-4)
  </details>
  <details>
    <summary><a href="#place-booking">Place Booking</a></summary>
    
    - [Attributes](#attributes-5)  
    - [Permissions](#permissions-5)
  </details>
  <details>
    <summary><a href="#room-booking">Room Booking</a></summary>
    
    - [Attributes](#attributes-6)  
    - [Permissions](#permissions-6)
  </details>
- [Hardware Bookings](#hardware-bookings)
  <details>
    <summary><a href="#hardware">Hardware</a></summary>
    
    - [Attributes](#attributes-7)  
    - [Permissions](#permissions-7)
  </details>
  <details>
    <summary><a href="#storage-location">Storage Location</a></summary>
    
    - [Attributes](#attributes-8)  
    - [Permissions](#permissions-8)
  </details>
  <details>
    <summary><a href="#hardware-booking">Hardware Booking</a></summary>
    
    - [Attributes](#attributes-9)  
    - [Permissions](#permissions-9)
  </details>
- [Relationships & Deletion Settings](#relationships--deletion-settings)



## General Overview

![db_booking](https://github.com/user-attachments/assets/16dad241-a424-4fc4-b1d8-7d383090a471)


<details>
<summary> <i>Detailed Diagram</i> </summary>

![db_booking_detailed](https://github.com/user-attachments/assets/54a7f54e-fba5-4918-b54b-1f366c027eb9)


The type `id` refers to `relationship` attributes. If they can be found in each collection respectively, it means that the relation is **bidirectional** otherwise the relation only has **one direction**.
</details>


---
## User & Accounts
### Appwrite-Auth

The "Appwrite-Auth" collection is not part of the actual database system that needs to be created in the "databases" section of appwrite. It stands for the "Auth" section of the project.

#### Configurations
**Labels**
| User Role | Label |
| --- | --- |
| Admin | `admin` |
| PhD | `phd` |
| Student | `student` |

**Security**
| Setting | Value |
| --- | --- |
| Users Limit | unlimited |
| Session Length | 365 days |
| Sesstions Limit | 10 |
| Password history | off |
| Password dictianary | off |
| Personal data | off |
| Session alerts | off |
| Memberships Privacy | Name: on <br> Email: on <br> MFA Status: on |

**Auth Methods**
- E-mail/Password
- E-mail OTP
- Phone
- Magic URL
- JWT



### User
#### Attributes

<table>
  <thead>
    <tr>
      <th>#</th>
      <th>Attribute</th>
      <th>Data Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td><code>first_name</code></td>
      <td>string</td>
      <td>Determines the user's first name.</td>
    </tr>
    <tr>
      <td>2</td>
      <td><code>last_name</code></td>
      <td>string</td>
      <td>Determines the user's last name.</td>
    </tr>
    <tr>
      <td>3</td>
      <td><code>role</code></td>
      <td>enum</td>
      <td>
        Role of the user determining the user's access
        <br>    
        <br> 
              <code>admin</code>: has access to management pages, place/room/hardware booking
        <br>
            <code>phd</code>: has access to place/room/hardware booking
        <br>
            <code>student</code>: has access to place booking & to hardware booking, only if the <i>hardware elgibility</i> is set
        </td>
    </tr>
    <tr>
      <td>4</td>
      <td><code>email</code></td>
      <td>string</td>
      <td>Determines the user's e-mail address</td>
    </tr>
    <tr>
      <td>5</td>
      <td><code>time_quota</code></td>
      <td>integer</td>
      <td>
        States the (left) time quota of the user.
        <br>
        Students can book fix bookings if they book with time quota.
        <br>
        <code>null</code>: if user's role is <i>admin/phd</i> 
      </td>
    </tr>
    <tr>
      <td>6</td>
      <td><code>activation_code</code></td>
      <td>string</td>
      <td> Code generated when registering via course list. For a user to register properly the generated registration code that is sent via e-mail and the activation_code in the database have to match.</td>
    </tr>
    <tr>
      <td>7</td>
      <td><code>hardware_eligibility</code></td>
      <td>boolean</td>
      <td>Determines if the user is allowed to conduct hardware bookings.</td>
    </tr>
    <tr>
      <td>8</td>
      <td><code>placeBooking</code></td>
      <td>relationship</td>
      <td>Determines the place bookings the user has made.<br> More information can be found <a href="#relationships--deletion-settings">here</a>.</td>
    </tr>
    <tr>
      <td>9</td>
      <td><code>roomBooking</code></td>
      <td>relationship</td>
      <td>Determines the room bookings the user has made. <br> More information con be found <a href="#relationships--deletion-settings">here</a>.</td>
    </tr>
    <tr>
      <td>10</td>
      <td><code>hardwareBooking</code></td>
      <td>relationship</td>
      <td>Determines the hardware bookings the user has made.<br>  More information can be found <a href="#relationships--deletion-settings">here</a>.</td>
    </tr>
    <tr>
      <td>11</td>
      <td><code>maxTimeQuota</code></td>
      <td>relationship</td>
      <td>Determines the max. time quota that the <i>time quota</i> can adopt.<br> More information can be found <a href="#relationships--deletion-settings">here</a>.</td>
    </tr>
  </tbody>
</table>


#### Permissions

| User Roles  | Create | Read | Update | Delete |
|-------------|--------|------|--------|--------|
| Admin       | No    | Yes  | Yes    | Yes    |
| Student     | No    | Yes  | No    | No    |
| PhD         | No    | Yes  | No    | No    |

### Time Quota

#### Attributes

<table>
  <thead>
    <tr>
      <th>#</th>
      <th>Attribute</th>
      <th>Data Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td><code>max_value</code></td>
      <td>integer</td>
      <td>Determines the max value of the time quota the user can have as value for its <i>time quota</i> attribute.</td>
    </tr>
  </tbody>
</table>

#### Permissions

| User Roles  | Create | Read | Update | Delete |
|-------------|--------|------|--------|--------|
| Admin       | Yes    | Yes  | Yes    | No    |
| Student     | No    | Yes  | No    | No    |
| PhD         | Yes    | Yes  | Yes    | No    |

---
## Room & Place Bookings

![db_room_booking](https://github.com/user-attachments/assets/746ab9d9-d8e5-4159-b0c1-addc7d848351)

<details>
<summary> <i>Detailed Diagram</i> </summary>

![db_room_booking_detailed](https://github.com/user-attachments/assets/828300dd-8638-4d57-a71c-8c39fa0f8459)

</details>

### Place
#### Attributes

<table>
  <thead>
    <tr>
      <th>#</th>
      <th>Attribute</th>
      <th>Data Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td><code>place_id</code></td>
      <td>integer</td>
      <td>Determines ID of the place.</td>
    </tr>
    <tr>
      <td>2</td>
      <td><code>description</code></td>
      <td>string</td>
      <td>A description of the place.</td>
    </tr>
    <tr>
      <td>3</td>
      <td><code>deactivated</code></td>
      <td>boolean</td>
      <td>Determines whether the place is available for place bookings. If deactivated is <i>true</i> all bookings conducted for after this time will be deleted & the place will not be available for bookings untill deactivated is set to <i>false</i></td>
    </tr>
    <tr>
      <td>4</td>
      <td><code>utilization</code></td>
      <td>enum</td>
      <td>
        Determines the ratio of bookings that is done for the place.
        <br>
        <br>
        <code>high</code>: a utilization ratio of 2/3 or above
        <br>
        <code>medium</code>: a utilization of 1/3 or above
        <br>
        <code>low</code>: a utilization up to but not including 1/3
      </td>
    </tr>
    <tr>
      <td>5</td>
      <td><code>room</code></td>
      <td>relationship</td>
      <td>Determines the room the place is located in.<br> More information can be found <a href="#relationships--deletion-settings">here</a>.</td>
    </tr>
    <tr>
      <td>6</td>
      <td><code>feature</code></td>
      <td>relationship</td>
      <td>Determines the feature the place includes.<br> More information can be found <a href="#relationships--deletion-settings">here</a>.</td>
    </tr>
  </tbody>
</table>

#### Permissions

| User Roles  | Create | Read | Update | Delete |
|-------------|--------|------|--------|--------|
| Admin       | No    | Yes  | Yes    | Yes    |
| Student     | No    | Yes  | No    | No    |
| PhD         | No    | Yes  | No    | No    |


### Feature
#### Attributes

<table>
  <thead>
    <tr>
      <th>#</th>
      <th>Attribute</th>
      <th>Data Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td><code>feature_name</code></td>
      <td>string</td>
      <td>Determines name of the feature.</td>
    </tr>
    <tr>
      <td>2</td>
      <td><code>place</code></td>
      <td>relationship</td>
      <td>Determines the places that contain the feature.<br> More information can be found <a href="#relationships--deletion-settings">here</a>.</td>
    </tr>
  </tbody>
</table>

#### Permissions

| User Roles  | Create | Read | Update | Delete |
|-------------|--------|------|--------|--------|
| Admin       | No    | Yes  | Yes    | Yes    |
| Student     | No    | Yes  | No    | No    |
| PhD         | No    | Yes  | No    | No    |

### Room
#### Attributes

<table>
  <thead>
    <tr>
      <th>#</th>
      <th>Attribute</th>
      <th>Data Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td><code>room_number</code></td>
      <td>string</td>
      <td>
        Determines number of the room.
        <br>
        Room Numbers are entries that look as follows: S220|09,
        with <b>S</b> beeing the <i>campus</i>, <b>220</b> beeing the <i>number of the building</i>, and <b>09</b> beeing the <i>room number</i>
      </td>
    </tr>
    <tr>
      <td>2</td>
      <td><code>description</code></td>
      <td>string</td>
      <td>A description of the room.</td>
    </tr>
    <td>3</td>
      <td><code>deactivated</code></td>
      <td>boolean</td>
      <td>Determines whether the room is available for room/place bookings. If deactivated is <i>true</i> all bookings related to the room conducted for after this time will be deleted & the room or its places will not be available for bookings untill deactivated is set to <i>false</i>.</td>
    <tr>
      <td>4</td>
      <td><code>num_places</code></td>
      <td>integer</td>
      <td>Determines the number of places withing the room.</td>
    </tr>
    <tr>
      <td>5</td>
      <td><code>place</code></td>
      <td>relationship</td>
      <td>Determines the places located in the room.<br> More information can be found <a href="#relationships--deletion-settings">here</a>.</td>
    </tr>
    <tr>
      <td>6</td>
      <td><code>roomBooking</code></td>
      <td>relationship</td>
      <td>Determines the room bookings connected to the booking.<br> More information can be found <a href="#relationships--deletion-settings">here</a>.</td>
    </tr>
  </tbody>
</table>


#### Permissions

| User Roles  | Create | Read | Update | Delete |
|-------------|--------|------|--------|--------|
| Admin       | No    | Yes  | Yes    | Yes    |
| Student     | No    | Yes  | No    | No    |
| PhD         | No    | Yes  | No    | No    |

### Place Booking
#### Attributes

<table>
  <thead>
    <tr>
      <th>#</th>
      <th>Attribute</th>
      <th>Data Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td><code>booking_type</code></td>
      <td>enum</td>
      <td>
        Determines type of the booking.
        <br>
        <br>
        <code>fix:</code>: place bookings conducted by <i>admin/phd</i>.
        <br>
        <code>blocked</code>: place bookings conducted by <i>students</i> using time quota.
        <br>
        <code>reserved</code>: place bookings conducted by <i>students</i> without using time quota.
        <br>
        <code>room</code>: place bookings that are connected to a room booking.
      </td>
    </tr>
    <tr>
      <td>2</td>
      <td><code>user</code></td>
      <td>relationship</td>
      <td>Determines the user that conducted the booking. <br> More information can be found <a href="#relationships--deletion-settings">here</a>. </td>
    </tr>
    <td>3</td>
      <td><code>start_time</code></td>
      <td>datetime</td>
      <td>Determines the start time of the booking slot.</td>
    <tr>
      <td>4</td>
      <td><code>end_time</code></td>
      <td>datetime</td>
      <td>Determines the end time of the booking slot.</td>
    </tr>
    <tr>
      <td>5</td>
      <td><code>place</code></td>
      <td>relationship</td>
      <td>Determines the place that is connected to the booking. <br> More information can be found <a href="#relationships--deletion-settings">here</a>.</td>
    </tr>
  </tbody>
</table>

#### Permissions

| User Roles  | Create | Read | Update | Delete |
|-------------|--------|------|--------|--------|
| Admin       | No    | Yes  | No    | No    |
| Student     | No    | Yes  | No    | No    |
| PhD         | No    | Yes  | No    | No    |

### Room Booking
#### Attributes

<table>
  <thead>
    <tr>
      <th>#</th>
      <th>Attribute</th>
      <th>Data Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td><code>user</code></td>
      <td>relationship</td>
      <td>Determines the user that conducted the booking. <br> More information can be found <a href="#relationships--deletion-settings">here</a>. </td>
    </tr>
    <td>2</td>
      <td><code>start_time</code></td>
      <td>datetime</td>
      <td>Determines the start time of the booking slot.</td>
    <tr>
      <td>3</td>
      <td><code>end_time</code></td>
      <td>datetime</td>
      <td>Determines the end time of the booking slot.</td>
    </tr>
    <tr>
      <td>4</td>
      <td><code>room</code></td>
      <td>relationship</td>
      <td>Determines the room that is connected to the booking. <br> More information can be found <a href="#relationships--deletion-settings">here</a>.</td>
    </tr>
    <tr>
      <td>5</td>
      <td><code>placeBooking</code></td>
      <td>relationship</td>
      <td>Determines the bookings of the places connected to the specific room booking. <br> More information can be found <a href="#relationships--deletion-settings">here</a>.</td>
    </tr>
  </tbody>
</table>

#### Permissions

| User Roles  | Create | Read | Update | Delete |
|-------------|--------|------|--------|--------|
| Admin       | No    | Yes  | No    | No    |
| Student     | No    | Yes  | No    | No    |
| PhD         | No    | Yes  | No    | No    |

---
## Hardware Bookings

![db_hardware_booking](https://github.com/user-attachments/assets/6f56a81d-9f2a-4305-bb69-74f3dea5c5e0)


<details>
<summary> <i>Detailed Diagram</i> </summary>

![db_hardware_booking_detailed](https://github.com/user-attachments/assets/ee21ad64-da5b-4f6f-ac32-d8decef02ec0)
</details>

### Hardware
#### Attributes


<table>
  <thead>
    <tr>
      <th>#</th>
      <th>Attribute</th>
      <th>Data Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td><code>hardware_name</code></td>
      <td>string</td>
      <td>Determines the name of the hardware.</td>
    </tr>
    <tr>
      <td>2</td>
      <td><code>cost_center_number</code></td>
      <td>integer</td>
      <td>Determines hardware's cost center number.</td>
    </tr>
    <tr>
      <td>3</td>
      <td><code>stock_number</code></td>
      <td>integer</td>
      <td>Determines the hardware's stock number </td>
    </tr>
    <tr>
      <td>4</td>
      <td><code>max_booking_time</code></td>
      <td>integer</td>
      <td>Determines the maximal booking time for the hardware.</td>
    </tr>
    <tr>
      <td>5</td>
      <td><code>category</code></td>
      <td>enum</td>
      <td>
        States the category of the hardware.
        <br>
        <br>
        <code>Laptops</code>
        <br>
        <code>VR/AR-Glasses</code>
         <br>
        <code>Measurement-Hardware</code>
         <br>
        <code>Other</code>
      </td>
    </tr>
    <tr>
      <td>6</td>
      <td><code>deactivated</code></td>
      <td>boolean</td>
      <td> Determines if the hardware is available for hardware bookings. If deactivated is <i>true</i> all bookings related to the hardware conducted for after this time will be deleted & the hardware will not be available for bookings untill deactivated is set to <i>false</i>.</td>
    </tr>
    <tr>
      <td>7</td>
      <td><code>is_available</code></td>
      <td>boolean</td>
      <td>Determines if the hardware is available. This attribute can be set to <i>true</i> if the hardware was returned after a booking and to <i>false</i> if the hardware was not returned. </td>
    </tr>
    <tr>
      <td>8</td>
      <td><code>hardwareBooking</code></td>
      <td>relationship</td>
      <td>Determines the hardware bookings connected to the hardware.<br>  More information can be found <a href="#relationships--deletion-settings">here</a>.</td>
    </tr>
    <tr>
      <td>9</td>
      <td><code>storageLocation</code></td>
      <td>relationship</td>
      <td>Determines storage location of the hardware.<br> More information can be found <a href="#relationships--deletion-settings">here</a>.</td>
    </tr>
  </tbody>
</table>



#### Permissions

| User Roles  | Create | Read | Update | Delete |
|-------------|--------|------|--------|--------|
| Admin       | Yes    | Yes  | Yes    | Yes    |
| Student     | No    | Yes  | No    | No    |
| PhD         | No    | Yes  | No    | No    |

### Storage Location
#### Attributes

<table>
  <thead>
    <tr>
      <th>#</th>
      <th>Attribute</th>
      <th>Data Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td><code>storage_id</code></td>
      <td>integer</td>
      <td>Determines the ID of the shelf where the hardware is stored.</td>
    </tr>
    <tr>
      <td>2</td>
      <td><code>room_number</code></td>
      <td>integer</td>
      <td>Determines the number of the room the shelf is located in.</td>
    </tr>
    <tr>
      <td>3</td>
      <td><code>shelf_slot</code></td>
      <td>integer</td>
      <td>Determines the number of the slot on the shelf.</td>
    </tr>
    <tr>
      <td>4</td>
      <td><code>hardware</code></td>
      <td>relationship</td>
      <td>Determines the hardware that is located in the storage location.<br> More information can be found <a href="#relationships--deletion-settings">here</a>.</td>
    </tr>
  </tbody>
</table>


#### Permissions

| User Roles  | Create | Read | Update | Delete |
|-------------|--------|------|--------|--------|
| Admin       | Yes    | Yes  | Yes    | Yes    |
| Student     | No    | Yes  | No    | No    |
| PhD         | No    | Yes  | No    | No    |

### Hardware Booking
#### Attributes

<table>
  <thead>
    <tr>
      <th>#</th>
      <th>Attribute</th>
      <th>Data Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td><code>user</code></td>
      <td>relationship</td>
      <td>Determines the user that conducted the booking. <br> More information can be found <a href="#relationships--deletion-settings">here</a>. </td>
    </tr>
    <td>2</td>
      <td><code>start_time</code></td>
      <td>datetime</td>
      <td>Determines the start time of the booking slot.</td>
    <tr>
      <td>3</td>
      <td><code>end_time</code></td>
      <td>datetime</td>
      <td>Determines the end time of the booking slot.</td>
    </tr>
    <tr>
      <td>4</td>
      <td><code>hardware</code></td>
      <td>relationship</td>
      <td>Determines the hardware that is connected to the booking. <br> More information can be found <a href="#relationships--deletion-settings">here</a>.</td>
    </tr>
  </tbody>
</table>


#### Permissions

| User Roles  | Create | Read | Update | Delete |
|-------------|--------|------|--------|--------|
| Admin       | No    | Yes  | Yes    | Yes    |
| Student     | No    | Yes  | No    | No    |
| PhD         | No    | Yes  | No    | No    |

--- 
## Relationships & Deletion Settings

Each arrow describes the direction of relation from one collection to the other, where:\
:arrow_right: means "**one directional**" and\
:left_right_arrow: means "**bidirectional**"


| Relationship | Deletion Setting |
| --- | --- |
| User :left_right_arrow: PlaceBooking | Set NULL |
| User :left_right_arrow: RoomBooking | Set NULL |
| User :left_right_arrow: HardwareBooking | Set NULL |
| User :arrow_right: TimeQuota | Restrict |
| PlaceBooking :left_right_arrow: Place | Set NULL |
| HardwareBooking :left_right_arrow: Hardware | Set NULL |
| RoomBooking :arrow_right: PlaceBooking | Cascade |
| RoomBooking :left_right_arrow: Room | Set NULL |
| Room :left_right_arrow: Place | Set NULL |
| Place :left_right_arrow: Feature | Set NULL |
| Hardware :left_right_arrow: StorageLocation | Set NULL |
 