# Project Documentation

## 1. Introduction

### 1.1 Project Title

**Movie Ticket Booking Management**

### 1.2 Objective

The objective of this project is to provide a structured movie ticket booking process that allows customers to request tickets while enabling staff to manage availability, pricing, confirmation, processing, and status updates.

### 1.3 Platform

The application was designed using Pega Blueprint and built using Pega App Studio on Pega Platform.

## 2. Application Workflow

### Request Intake
Customers enter the required booking information. The system validates the submitted details and sends an acknowledgement.

### Availability Check
The application checks whether the requested movie, show, and seats are available.

### Cost Calculation
The booking cost is calculated using the available pricing information and applicable rules.

### Customer Confirmation
The customer reviews the booking summary and confirms the request.

### Booking Processing
Booking staff review and process the confirmed request while monitoring the SLA.

### Status Tracking
The booking status is monitored and relevant staff/customer notifications can be generated.

## 3. Case Type

### Booking Request

The Booking Request case type represents the main end-to-end business process.

## 4. Data Model

The Blueprint generated eight data objects:

1. Customer
2. Movie Booking
3. Movie
4. Theatre
5. Show
6. Seat
7. Notification
8. SLA Definition

These objects represent the main information required to support movie booking operations.

## 5. Personas

### Customer
Searches for movies, selects shows and seats, submits requests, reviews booking details, confirms bookings, and receives notifications.

### Booking Staff
Maintains movie, theatre, show, timing, and seat information; checks availability; processes booking requests; and communicates booking status.

### Theatre Manager
Oversees theatre operations, monitors booking workflows, manages escalations, and reviews service performance.

### Application Control Agent
Represents the autonomous application-level agent available within the Pega application.

## 6. Benefits

- Structured end-to-end booking workflow
- Reduced manual processing
- Better visibility of booking status
- Centralized movie, show, theatre, and seat information
- Consistent cost calculation
- Improved customer communication
- SLA-aware processing

## 7. Conclusion

The Movie Ticket Booking Management application demonstrates how a business process can be modeled with Pega Blueprint and implemented through Pega App Studio. The solution combines case management, workflow stages, data objects, personas, and application capabilities into a single booking process.
