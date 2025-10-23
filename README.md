# Utility Meter Services

A blockchain-based metering platform designed for utility service providers. This smart contract manages the complete lifecycle of utility meters including installation tracking, reading collection, data verification, and maintenance scheduling.

## Core Functionality

The contract handles meter installation coordination with service address mapping, automated reading collection with timestamp verification, and comprehensive maintenance record keeping. Built using Clarity maps for efficient storage and retrieval of meter data across different service locations.

## Key Features

- **Meter Installation**: Register new meters with service address, type classification, and installer tracking
- **Reading Management**: Record consumption readings with automatic timestamping and verification workflow
- **Maintenance Scheduling**: Track service records and schedule future maintenance dates
- **Status Control**: Owner-level controls for meter status updates and reading verification

The implementation leverages principal validation for access control and includes proper error handling for edge cases like duplicate installations and unauthorized access attempts.
