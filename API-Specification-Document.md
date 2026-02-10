# External API Specification for Electric Scooter Rental System

## 1 Introduction

This document defines the external API specifications for the electric scooter rental system, applicable to front-end development, back-end implementation, test validation, and course demonstrations. The system adopts a Client-Server architecture, with the client based on the UniApp framework (supporting multi-end compilation for H5/mini-program/APP), the server providing RESTful HTTP APIs, and data persistence implemented using a MySQL database. The base path for all APIs is `/api/v1/`, running in the local development environment. Third-party services (payment, map) are implemented with mock APIs, with the path prefix `/mock/`.

---

## 2 API Overview

### 2.1 System Architecture Background

The system consists of three parts:

* Client: Multi-end application compiled by UniApp, responsible for user interaction and interface rendering;
* Server: Monolithic back-end application, handling business logic, authentication and authorization, and data operations;
* Data Storage Layer: MySQL database, storing core business data such as users, scooters, orders, and feedback.

The client communicates with the server via HTTP/HTTPS protocols, and the server interacts with the database through JDBC/ORM drivers.

### 2.2 API Type Classification

* Frontend-Backend APIs: RESTful APIs called by the client to the server, which is the main content of this document;
* Internal Module APIs: Calls between internal business modules of the server (e.g., order service calling scooter service), belonging to code-level contracts and not exposed externally;
* Third-Party System APIs: Integration points with external systems. In this project, mock implementations are provided with the `/mock/` path to retain structural compatibility.

### 2.3 Design Principles

* Resource paths use plural nouns (e.g., `/scooters`);
* Operational semantics are expressed by HTTP methods (GET for query, POST for creation, PUT for update, DELETE for deletion);
* All sensitive APIs must carry the Authorization header (Bearer Token);
* The response body is uniformly in JSON format, containing a `data` field for success and an `error` field for failure;
* API paths include version numbers (`/api/v1/`) to support subsequent iterations;
* Permission verification distinguishes between `user` and `admin` roles.

---

## 3 Detailed API Description

### 3.1 Core API List

|ID|API Name|Request Method|API Address|Usage Description|Corresponding Requirement ID|
|-|-|-|-|-|-|
|API-001|Get Available Scooter List|GET|/scooters|Query rentable scooters and location information|#4, #5|
|API-002|User Registration|POST|/users|Create a new user account|#1|
|API-003|User Login|POST|/auth/login|Verify credentials and return authentication token|#2|
|API-004|Create Order|POST|/bookings|Submit a scooter booking request|#5, #6|
|API-005|Query Personal Order History|GET|/users/{userId}/bookings|Get the user's historical order list|#7|
|API-006|Cancel Order|DELETE|/bookings/{bookingId}|Terminate an unstarted order|#8|
|API-007|Submit Fault Feedback|POST|/feedbacks|Users report equipment abnormalities|#12|
|API-008|Get Revenue Statistics|GET|/admin/revenue|Administrators view operational data|#14|
|API-009|Process Feedback Record|PUT|/feedbacks/{feedbackId}|Administrators update feedback status|#12|
|API-010|Get Scooter Location|GET|/scooters/{scooterId}/location|Query real-time coordinates of a specified vehicle|#9|
|API-011|Check User Permissions|GET|/auth/check|Verify Token validity and user role|#3|

### 3.2 Detailed API Explanations

#### API-001 Get Available Scooter List

* Request Parameters: status (string, optional), page (integer, optional), limit (integer, optional)
* Response Content: List of scooters (including ID, coordinates, power level, status), pagination information
* Status Codes: 200 (Success), 400 (Invalid Parameters), 500 (Server Error)

#### API-002 User Registration

* Request Parameters: email (string, required), password (string, required), name (string, required)
* Response Content: New user ID, email, name
* Status Codes: 201 (Created Successfully), 400 (Missing Fields), 409 (Email Already Exists)

#### API-003 User Login

* Request Parameters: email (string, required), password (string, required)
* Response Content: Authentication token, user ID, role
* Status Codes: 200 (Success), 401 (Invalid Credentials)

#### API-004 Create Order

* Request Parameters: scooter_id (string, required), user_id (string, required)
* Response Content: Order ID, associated scooter ID, user ID, status, creation time
* Status Codes: 201 (Success), 401 (Unauthorized), 409 (Vehicle Already Booked)

#### API-005 Query Personal Order History

* Request Parameters: None (user ID included in path)
* Response Content: Order list (including ID, scooter ID, status, start and end time)
* Status Codes: 200 (Success), 401 (Unauthorized), 404 (User Not Found)

#### API-006 Cancel Order

* Request Parameters: None (order ID included in path)
* Response Content: Order ID, updated status
* Status Codes: 200 (Success), 403 (No Operation Permission), 404 (Order Not Found)

#### API-007 Submit Fault Feedback

* Request Parameters: scooter_id (string, required), description (string, required), location (string, optional)
* Response Content: Feedback ID, scooter ID, status, creation time
* Status Codes: 201 (Success), 401 (Unauthorized)

#### API-008 Get Revenue Statistics

* Request Parameters: start_date (date, optional), end_date (date, optional)
* Response Content: Total revenue amount, total number of orders, average order amount
* Status Codes: 200 (Success), 403 (Insufficient Permissions)

#### API-009 Process Feedback Record

* Request Parameters: status (string, required), note (string, optional)
* Response Content: Feedback ID, updated status, processing notes, update time
* Status Codes: 200 (Success), 403 (Insufficient Permissions), 404 (Record Not Found)

#### API-010 Get Scooter Location

* Request Parameters: None (scooter ID included in path)
* Response Content: Latitude, longitude, timestamp
* Status Codes: 200 (Success), 404 (Vehicle Not Found)

#### API-011 Check User Permissions

* Request Parameters: None
* Response Content: User ID, role, Token expiration time
* Status Codes: 200 (Valid), 401 (Invalid or Expired)

---

## 4 API Testing Requirements

Testing must cover functional correctness, exception handling, response performance, and multi-end compatibility.

* Functional Testing: Verify that each API returns expected results in accordance with acceptance criteria;
* Exception Testing: Test scenarios such as missing parameters, unauthorized access, and resource conflicts;
* Performance Requirements: P95 response time in the local environment shall not exceed 800 milliseconds;
* Compatibility: Ensure that UniApp compilation to H5, WeChat Mini Program, and Android ends can all call the APIs normally;
* Acceptance Criteria: All Must-have APIs must be covered by automated test cases, and can be verified on-site during the Demo.

---

## 5 Appendix

### 5.1 HTTP Status Code Explanation

|Status Code|Meaning|Usage Scenario|
|-|-|-|
|200|Request Successful|Successful resource query and status update|
|201|Resource Created Successfully|User registration, order creation, etc.|
|400|Bad Request|Missing fields, illegal format|
|401|Unauthorized|Missing or invalid Token|
|403|Forbidden|Insufficient permissions (e.g., ordinary users accessing administrator APIs)|
|404|Not Found|Accessing non-existent orders or vehicles|
|409|Conflict|Repeated operations on the same resource (e.g., duplicate bookings)|
|500|Internal Server Error|Database exceptions, service crashes|