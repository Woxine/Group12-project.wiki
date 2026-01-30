# Electric Scooter Rental System - Initial Requirements Document

## 1. Introduction

The **Electric Scooter Rental System** is designed to provide a convenient and efficient solution for users to rent electric scooters in urban areas. This system aims to address the growing demand for eco-friendly and flexible transportation options, particularly for short-distance travel. The target audience includes **urban commuters**, **students**, and **tourists** who seek a quick and affordable way to navigate city environments. By leveraging modern technology, the system will streamline the rental process, enhance user experience, and ensure operational efficiency.

## 2. Functional Requirements

### 2.1 Overview

The system will support the following **priority 1 functionalities**:

| Function ID | Function Name |
| ------ |------ |
| 1 | User registration and login |
| 4 | Scooter location tracking |
| 5 | Rental booking |
| 6 | Payment processing |
| 8 | Rental history management |
| 12 | Scooter availability check |
| 16 | User profile management |
| 19 | Rental fee calculation |

### 2.2 Module Details

#### 2.2.1 User Registration and Login (ID: 1)

- **Description**: Users can register with their email and password, and log in to access system features.
- **Inputs**: Email, password
- **Outputs**: Account creation confirmation, login session
- **Error Handling**: Invalid email format, password strength requirements, account already exists
- **Associated Functions**: Profile management (ID: 16), rental booking (ID: 5)

#### 2.2.2 Scooter Location Tracking (ID: 4)

- **Description**: Real-time tracking of scooter locations using GPS technology.
- **Inputs**: Scooter ID
- **Outputs**: Current location coordinates, availability status
- **Error Handling**: GPS signal loss, location data timeout
- **Associated Functions**: Rental booking (ID: 5), availability check (ID: 12)

#### 2.2.3 Rental Booking (ID: 5)

- **Description**: Users can book a scooter by selecting a time slot and location.
- **Inputs**: Scooter ID, start time, end time
- **Outputs**: Booking confirmation, reservation ID
- **Error Handling**: Overlapping bookings, invalid time slots
- **Associated Functions**: Payment processing (ID: 6), fee calculation (ID: 19)

#### 2.2.4 Payment Processing (ID: 6)

- **Description**: Secure processing of rental payments through integrated payment gateways.
- **Inputs**: Payment method, amount
- **Outputs**: Payment confirmation, transaction ID
- **Error Handling**: Payment failure, insufficient funds
- **Associated Functions**: Rental booking (ID: 5), fee calculation (ID: 19)

#### 2.2.5 Rental History Management (ID: 8)

- **Description**: Users can view their past rental transactions and details.
- **Inputs**: User ID
- **Outputs**: List of past rentals with dates, durations, and costs
- **Error Handling**: No rental history found
- **Associated Functions**: User profile management (ID: 16)

#### 2.2.6 Scooter Availability Check (ID: 12)

- **Description**: Check the availability of scooters at specific locations and times.
- **Inputs**: Location, time range
- **Outputs**: List of available scooters with IDs
- **Error Handling**: No scooters available, invalid time range
- **Associated Functions**: Rental booking (ID: 5), location tracking (ID: 4)

#### 2.2.7 User Profile Management (ID: 16)

- **Description**: Users can update their personal information and preferences.
- **Inputs**: Updated user details (name, email, password)
- **Outputs**: Profile update confirmation
- **Error Handling**: Invalid email format, weak password
- **Associated Functions**: Registration and login (ID: 1), rental history (ID: 8)

#### 2.2.8 Rental Fee Calculation (ID: 19)

- **Description**: Calculate rental fees based on time duration and pricing model.
- **Inputs**: Start time, end time, pricing model
- **Outputs**: Total rental fee
- **Error Handling**: Invalid time range, pricing model errors
- **Associated Functions**: Payment processing (ID: 6), rental booking (ID: 5)

## 3. Non-Functional Requirement



## 4. User Stories

4.1 User
As a registered user, I want to browse electric scooter rental prices and reserve a specific scooter to make payment so that I can obtain usage authorization and view my reservation confirmation information.

4.2 Admin
As a system administrator, I want to configure detailed information/pricing for electric scooters and view weekly revenue statistics so that I can maintain operating costs and monitor business performance.

## 5. Data Model Design

### 5.1 Entity-Relationship Diagram

```
User --< Booking >-- Scooter
      |             | 
      |--<payment>--|
```

### 5.2 Core Data Dictionary

**User Table**

| Field Name | Data Type | Description |
| ------ |------ |------ |
| user_id | PK | Unique user identifier |
| name | String | User's full name |
| email | String | User's email address |
| password_hash | String | Hashed password for security |
| registration_date | DateTime | Date of account creation |

**Scooter Table**

| Field Name | Data Type | Description |
| ------ |------ |------ |
| scooter_id | PK | Unique scooter identifier |
| current_location | GeoPoint | Current GPS coordinates |
| status | Enum | Availability status (available, in_use, maintenance) |
| last_maintenance_date | DateTime | Date of last maintenance |

**Booking Table**

| Field Name | Data Type | Description |
| ------ |------ |------ |
| booking_id | PK | Unique booking identifier |
| user_id | FK | Reference to User table |
| scooter_id | FK | Reference to Scooter table |
| start_time | DateTime | Rental start time |
| end_time | DateTime | Rental end time |
| total_fee | Decimal | Calculated rental fee |
| status | Enum | Booking status (confirmed, completed, cancelled) |

**Payment Table**

| Field Name | Data Type | Description |
| ------ |------ |------ |
| payment_id | PK | Unique payment identifier |
| booking_id | FK | Reference to Booking table |
| amount | Decimal | Payment amount |
| payment_method | String | Payment method used |
| transaction_date | DateTime | Date and time of transaction |
| status | Enum | Payment status (success, failed) |

