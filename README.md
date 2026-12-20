# Mobilati – Electric Scooter Rental & Fleet Management System

<p align="center">   <img src="docs/images/screen.jpeg" alt="Mobilati Platform Preview" width="100%"> </p>

<p align="center">   Complete Fleet, Rental & Store Management Solution

React.js · Node.js · Express.js · MySQL · REST API

</p>

---

## Overview

**Mobilati** is a comprehensive web-based management platform designed for businesses specializing in electric scooter rentals.

The system centralizes fleet management, rental operations, customer records, store administration, maintenance tracking, and financial performance monitoring within a modern and responsive interface.

It provides business owners and administrators with real-time visibility into fleet availability, rental contracts, operational expenses, and vehicle profitability.

## Key Features

### 1. Dashboard & Business Analytics

- Fleet overview and operational statistics.
- Available and rented scooters.
- Revenue and financial indicators.
- Maintenance and battery alerts.
- Rental activity monitoring.
- Business performance analytics.

### 2. Electric Scooter Fleet Management

- Complete scooter inventory management.
- Technical specifications and vehicle profiles.
- Scooter photos and detailed information.
- Vehicle status tracking.
- Battery level and mileage monitoring.
- Vehicle history and rental records.
- Store assignment and fleet organization.

### 3. Vehicle Models Management

- Scooter model catalog.
- Manufacturer and technical specifications.
- Battery capacity and autonomy.
- Power and vehicle characteristics.
- Default hourly rental pricing.
- Model management and configuration.

### 4. Customer Management

- Customer registration and profiles.
- Personal information and identification records.
- Identity document management.
- Customer rental history.
- Customer financial overview.
- Search and filtering capabilities.

### 5. Rental & Contract Management

- Create and manage rental contracts.
- Automatic contract number generation.
- Customer and available scooter selection.
- Rental period and location management.
- Automatic rental amount calculation.
- Hourly pricing configuration.
- Deposit management.
- Rental extension and modification.
- Contract closure and return inspection.
- PDF rental contract generation.
- Rental history and status tracking.

### 6. Fleet Availability & Planning

- Interactive fleet availability calendar.
- Daily, weekly, and monthly views.
- Hourly scheduling visualization.
- Rental period monitoring.
- Vehicle availability tracking.
- Automatic overlapping rental detection.
- Store, model, and status filters.

### 7. Accidents & Maintenance Management

- Accident and incident reporting.
- Damage descriptions and photo attachments.
- Estimated repair costs.
- Reimbursement tracking.
- Maintenance status management.
- Vehicle incident history.
- Automatic vehicle unavailability after incidents.

### 8. Operating Expenses Management

- Vehicle-related expense tracking.
- Repairs and maintenance costs.
- Battery replacement expenses.
- Cleaning and operating costs.
- Expense records and supporting documents.
- Financial history per vehicle.

### 9. Financial Management & Profitability

- Revenue monitoring.
- Operating expense tracking.
- Net profit calculation.
- Profitability per scooter.
- Profitability per vehicle model.
- Global financial performance.
- Date-range filtering.
- Vehicle utilization rate.
- Financial reports and analytics.

### 10. Multi-Store Management

- Multiple store management.
- Store information and configuration.
- Vehicle assignment to stores.
- Fleet distribution monitoring.
- Store-based filtering and reporting.

### 11. User Management & Permissions

- User account management.
- Administrator and guest roles.
- Role-based access control (RBAC).
- Module-level permissions.
- View, create, update, and delete permissions.
- User session management.
- Password management.

### 12. Audit & Activity Tracking

- Centralized activity logging.
- User action tracking.
- Module-based audit history.
- Activity filtering by user and date.
- Security and administrative traceability.

### 13. Reports & Document Generation

- Rental contract PDF generation.
- Vehicle reports.
- Customer reports.
- Fleet inventory reports.
- Financial and profitability reports.
- PDF and Excel exports.

### 14. Database Backup & Recovery

- Automated database backup scheduling.
- Manual backup operations.
- Backup history management.
- Database restoration capabilities.
- Backup retention management.

## Technology Stack

| Technology     | Purpose                         |
| -------------- | ------------------------------- |
| React.js       | Frontend development            |
| Node.js        | Backend runtime                 |
| Express.js     | REST API framework              |
| MySQL 8        | Relational database             |
| Sequelize ORM  | Database management             |
| JWT            | Authentication                  |
| React Router   | Frontend routing                |
| Tailwind CSS   | UI styling                      |
| TanStack Query | Server state management         |
| FullCalendar   | Fleet scheduling                |
| Recharts       | Data visualization              |
| Puppeteer      | PDF generation                  |
| Docker         | Deployment and containerization |
| Nginx          | Reverse proxy and web server    |
| Linux          | Server infrastructure           |

## System Architecture

The application follows a modular client-server architecture with REST API communication.

```text
                  USERS
                    |
                    v
              NGINX / HTTPS
                    |
                    v
              REACT FRONTEND
                    |
                    | REST API / JSON
                    |
                    v
              EXPRESS.JS API
                    |
          +---------+---------+
          |         |         |
          v         v         v
       JWT AUTH  BUSINESS   PUPPETEER
                 LOGIC      PDF REPORTS
                    |
                    v
                SEQUELIZE
                    |
                    v
                 MYSQL 8
```

## Security & Access Control

- JWT access and refresh token authentication.
- Secure password hashing.
- Role-based access control.
- Backend permission enforcement.
- Protected API endpoints.
- Input validation and sanitization.
- Secure file uploads.
- Session expiration and management.
- Centralized audit logging.
- Database backup protection.

## Deployment & Infrastructure

Designed for production deployment on Linux environments.

- Production-ready React build.
- Node.js and Express.js backend.
- MySQL database integration.
- Nginx reverse proxy.
- Docker-based deployment support.
- Environment-based configuration.
- Production packaging for compatible Node.js hosting environments.

## Screenshots

### Dashboard & Analytics
<p align="center">   <img src="docs/images/dashboard.jpeg" alt="Mobilati Platform Preview" width="70%"> </p>

### Fleet Management
<p align="center">   <img src="docs/images/moto_list.jpeg" alt="Mobilati Platform Preview" width="70%"> </p>

### Scooter Details
<p align="center">   <img src="docs/images/04.PNG" alt="Mobilati Platform Preview" width="70%"> </p>

### Fleet Availability Calendar
<p align="center">   <img src="docs/images/05.jpeg" alt="Mobilati Platform Preview" width="70%"> </p>

**Core Platform Completed.**

Security hardening, production-readiness validation, and the latest planned enhancements are tracked separately.

## Author

**Multisphere IT**

Full Stack Development | Software Architecture

Website: [https://multisphere-it.com](https://multisphere-it.com)

GitHub: [https://github.com/Abderrahim-Gharbi](https://github.com/Abderrahim-Gharbi)

---

\<p align="center">
&#x20; \*\*Mobilati – Smart Fleet Management. Simplified Rentals.\*\*
\</p>
