# Decentralized Autonomous Delivery Platform

A fully on-chain blockchain-based logistics platform for managing autonomous delivery services with smart routing, escrow payments, and fleet management. All operations and data storage are executed entirely on the blockchain.

## Overview

This smart contract implements a comprehensive delivery platform that enables:
- Autonomous vehicle fleet management
- Intelligent route planning and optimization
- Secure escrow payment system
- Real-time shipment tracking
- Customer profile management
- Performance analytics and reporting

## Core Features

### Shipment Management
- Create delivery shipments with comprehensive tracking
- Automatic cost calculation based on distance, weight, and priority
- Real-time status updates throughout delivery lifecycle
- Secure escrow payment system with automatic release upon completion
- Support for package dimensions, declared value, and handling instructions

### Vehicle Fleet Management
- Register delivery vehicles (aerial drones, ground trucks, delivery robots)
- Real-time location tracking and status updates
- Cargo capacity and load management
- Maintenance scheduling and power level monitoring
- Performance rating and delivery completion tracking

### Route Optimization
- Intelligent multi-stop route planning
- Waypoint navigation with distance calculations
- Cost estimation and completion time prediction
- Route status tracking from planning to completion
- Automatic shipment assignment to optimal routes

### Payment System
- Escrow-based secure payments
- Automatic fee calculation including insurance premiums
- Platform commission management
- Operator payment distribution upon delivery completion
- Emergency refund capabilities

## Contract Constants

### Error Codes
- `ERR-UNAUTHORIZED-ACCESS (u100)`: Insufficient permissions
- `ERR-SHIPMENT-NOT-FOUND (u101)`: Invalid shipment ID
- `ERR-INVALID-DELIVERY-STATUS (u102)`: Invalid status transition
- `ERR-INSUFFICIENT-PAYMENT (u103)`: Payment amount too low
- `ERR-DUPLICATE-ENTRY (u104)`: Duplicate operation attempted
- `ERR-INVALID-LOCATION-DATA (u105)`: Invalid coordinates
- `ERR-DELIVERY-VEHICLE-UNAVAILABLE (u106)`: Vehicle not available
- `ERR-VEHICLE-NOT-REGISTERED (u107)`: Vehicle does not exist
- `ERR-DELIVERY-ROUTE-NOT-FOUND (u108)`: Route does not exist
- `ERR-INVALID-CARGO-CAPACITY (u109)`: Invalid capacity value
- `ERR-DELIVERY-DEADLINE-EXPIRED (u110)`: Deadline has passed
- `ERR-INVALID-INPUT-PARAMETERS (u111)`: Invalid function parameters
- `ERR-AMOUNT-EXCEEDS-MAXIMUM (u112)`: Amount too large
- `ERR-INVALID-PACKAGE-DIMENSIONS (u113)`: Invalid package size

### Delivery Status Values
- `delivery-status-awaiting-pickup (u0)`: Waiting for collection
- `delivery-status-collected (u1)`: Package collected
- `delivery-status-in-transit (u2)`: En route to destination
- `delivery-status-out-for-delivery (u3)`: Final delivery stage
- `delivery-status-completed (u4)`: Successfully delivered
- `delivery-status-failed (u5)`: Delivery unsuccessful
- `delivery-status-cancelled (u6)`: Shipment cancelled

### Vehicle Types
- `vehicle-type-aerial-drone (u0)`: Air-based delivery drone
- `vehicle-type-ground-truck (u1)`: Ground-based delivery truck
- `vehicle-type-delivery-robot (u2)`: Small autonomous robot

## Core Functions

### Shipment Operations

#### `create-delivery-shipment`
Creates a new delivery shipment with comprehensive tracking information.

**Parameters:**
- `delivery-recipient`: Recipient's principal address
- `pickup-coordinates`: Origin location coordinates
- `destination-coordinates`: Delivery destination coordinates
- `package-weight`: Package weight in appropriate units
- `package-dimensions`: Length, width, height dimensions
- `declared-value`: Declared package value for insurance
- `pickup-deadline-timestamp`: Latest pickup time
- `delivery-deadline-timestamp`: Required delivery time
- `handling-instructions`: Special handling requirements

**Returns:** Unique shipment ID

#### `update-shipment-delivery-status`
Updates the current status of a shipment.

**Parameters:**
- `shipment-id`: Unique shipment identifier
- `new-delivery-status`: New status code

### Vehicle Management

#### `register-delivery-vehicle`
Registers a new delivery vehicle in the fleet.

**Parameters:**
- `vehicle-classification`: Vehicle type identifier
- `initial-coordinates`: Starting location
- `cargo-capacity`: Maximum cargo capacity
- `vehicle-operator`: Operator's principal address

**Returns:** Unique vehicle ID

#### `update-vehicle-coordinates`
Updates a vehicle's current location.

**Parameters:**
- `vehicle-id`: Vehicle identifier
- `new-coordinates`: Current location coordinates

#### `update-vehicle-operational-status`
Updates vehicle availability and power status.

**Parameters:**
- `vehicle-id`: Vehicle identifier
- `new-operational-status`: Status code (available/busy/maintenance/offline)
- `power-level`: Current power percentage

### Route Planning

#### `create-optimized-delivery-route`
Creates an optimized delivery route for multiple shipments.

**Parameters:**
- `assigned-vehicle`: Vehicle ID for route execution
- `route-shipment-list`: List of shipment IDs to include
- `navigation-waypoints`: Ordered list of route coordinates

**Returns:** Unique route ID

#### `initiate-delivery-route`
Starts execution of a planned delivery route.

**Parameters:**
- `route-id`: Route identifier

#### `complete-delivery-route`
Marks a delivery route as completed.

**Parameters:**
- `route-id`: Route identifier

### Query Functions

#### `get-shipment-details`
Retrieves comprehensive shipment information.

#### `get-vehicle-information`
Returns vehicle status and specifications.

#### `get-delivery-route-details`
Provides route information and progress.

#### `get-customer-profile`
Returns customer activity and preferences.

#### `get-platform-analytics`
Provides platform-wide performance metrics.

#### `estimate-delivery-costs`
Calculates shipping costs for a potential delivery.

**Parameters:**
- `pickup-coordinates`: Origin location
- `destination-coordinates`: Delivery location
- `package-weight`: Package weight
- `priority-level`: Delivery priority (affects cost)

## Administrative Functions

### Platform Management

#### `set-platform-commission-rate`
Updates the platform's commission percentage (admin only).

#### `emergency-cancel-route`
Cancels an active route in emergency situations (admin only).

#### `withdraw-platform-earnings`
Allows platform administrator to withdraw accumulated fees (admin only).

#### `emergency-refund-shipment`
Processes emergency refunds for problematic shipments (admin only).

### Performance Tracking

#### `record-daily-performance-metrics`
Records daily platform performance data (admin only).

#### `schedule-vehicle-maintenance`
Marks a vehicle for maintenance.

#### `complete-vehicle-maintenance`
Returns a vehicle to active service after maintenance.

## Data Structures

### Shipment Registry
Stores comprehensive shipment information including origin, destination, package details, pricing, status, assigned vehicle, route, timestamps, and handling instructions.

### Vehicle Fleet Registry
Maintains vehicle specifications, current location, capacity, status, operator information, maintenance history, and performance metrics.

### Route Registry
Tracks route assignments, shipment lists, navigation waypoints, distance calculations, timing estimates, costs, and completion status.

### Payment Escrow System
Manages escrowed payments with release conditions and refund capabilities.

### Customer Profiles
Stores shipping history, delivery preferences, reputation scores, and notification settings.

## Usage Examples

### Creating a Shipment
```clarity
(create-delivery-shipment 
  'SP1RECIPIENT123
  { x-coordinate: 100, y-coordinate: 200 }
  { x-coordinate: 300, y-coordinate: 400 }
  u5000  ; 5kg
  { length: u30, width: u20, height: u10 }
  u100000  ; 100 STX value
  u1000  ; pickup deadline
  u2000  ; delivery deadline
  "Handle with care"
)
```

### Registering a Vehicle
```clarity
(register-delivery-vehicle 
  vehicle-type-aerial-drone
  { x-coordinate: 0, y-coordinate: 0 }
  u10000  ; 10kg capacity
  'SP1OPERATOR123
)
```

### Creating a Route
```clarity
(create-optimized-delivery-route 
  u1  ; vehicle ID
  (list u1 u2 u3)  ; shipment IDs
  (list 
    { x-coordinate: 0, y-coordinate: 0 }
    { x-coordinate: 100, y-coordinate: 200 }
    { x-coordinate: 300, y-coordinate: 400 }
  )
)
```

## System Limits

- Maximum shipment value: 1 billion STX
- Maximum package weight: 100kg
- Maximum dimension size: 100m
- Maximum transaction amount: 1 billion STX
- Maximum vehicles per operator: 10
- Maximum shipments per route: 50
- Maximum waypoints per route: 50

## Security Features

- Role-based access control with administrator privileges
- Shipment stakeholder verification (sender, recipient, operator)
- Vehicle operator authorization checks
- Input validation for all parameters
- Coordinate boundary validation
- Amount and capacity limit enforcement
- Escrow-based secure payments
- Emergency functions for dispute resolution

## Platform Economics

- Dynamic pricing based on distance, weight, and priority
- Insurance premiums calculated as percentage of declared value
- Platform commission system with configurable rates
- Automatic payment distribution to vehicle operators
- Emergency refund capabilities
- Operator earnings tracking