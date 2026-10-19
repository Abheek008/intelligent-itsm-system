# Intelligent IT Service Management & Incident Resolution System (I-ITSM)

An intelligent IT service management platform designed to streamline incident reporting, assignment, prioritization, tracking, and resolution through automated workflows and data-driven insights.

## 📌 Overview

The Intelligent IT Service Management & Incident Resolution System (I-ITSM) is a full-stack application designed to help organizations manage IT incidents efficiently.

Employees can report technical issues, technicians can manage and resolve assigned incidents, and administrators can oversee users, incidents, and system performance.

The system aims to improve incident resolution through intelligent prioritization, automated assignment, Service Level Agreement (SLA) monitoring, notifications, and incident analytics.

This project is being developed as part of an Object-Oriented Programming (OOP) course project.

## 🎯 Objectives

- Simplify IT incident reporting and tracking.
- Implement role-based access for employees, technicians, and administrators.
- Apply object-oriented programming principles to a practical application.
- Automate incident prioritization and technician assignment.
- Monitor SLA deadlines and identify incidents at risk of missing them.
- Provide analytics to understand incident trends and resolution performance.
- Improve maintainability through modular architecture and reusable components.

## ✨ Planned Features

### 1. User Authentication and Role Management
- Secure user registration and login.
- Role-based access control.
- Separate permissions for employees, technicians, and administrators.

### 2. Incident Management
- Create, view, update, and track incidents.
- Categorize incidents by type and severity.
- Maintain incident status throughout its lifecycle.
- Add comments and resolution details.
- Maintain an audit trail of important incident updates.

### 3. Intelligent Incident Prioritization
- Calculate incident priority using factors such as impact and urgency.
- Assign appropriate priority levels to incidents.
- Support consistent and transparent prioritization rules.

### 4. Automated Technician Assignment
- Assign incidents based on technician skills and availability.
- Consider technician workload when distributing incidents.
- Reduce manual assignment effort.

### 5. SLA Monitoring
- Define resolution deadlines based on incident priority.
- Track SLA deadlines and resolution times.
- Identify incidents approaching or exceeding their deadlines.

### 6. Notifications
- Notify users about important incident updates.
- Inform technicians when incidents are assigned to them.
- Provide reminders for approaching SLA deadlines.

### 7. Analytics Dashboard
- Display incident counts by status and priority.
- Track average incident resolution time.
- Analyze technician workload.
- Visualize SLA compliance and incident trends.

### 8. Intelligent Assistance
- Identify potentially duplicate incidents.
- Detect incidents that may be at risk of SLA violations.
- Provide useful recommendations to support incident management.

> Note: These are planned capabilities. Features will be implemented and refined according to the project requirements and development progress.

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Frontend | React |
| Frontend tooling | Vite |
| Backend | Java, Spring Boot |
| Database | PostgreSQL |
| ORM and database access | Spring Data JPA, Hibernate |
| Authentication and authorization | Spring Security |
| API communication | REST APIs |
| Testing | JUnit, Mockito |
| API testing | Postman |
| Version control | Git and GitHub |

## 🏗️ System Architecture

The application follows a layered full-stack architecture.

```text
                 ┌─────────────────────────┐
                 │      React Frontend     │
                 │                         │
                 │ Dashboards, Forms, UI   │
                 └────────────┬────────────┘
                              │
                         REST APIs
                              │
                 ┌────────────▼────────────┐
                 │   Spring Boot Backend   │
                 │                         │
                 │ Controllers             │
                 │ Services and Business   │
                 │ Logic                   │
                 │ Security                │
                 └────────────┬────────────┘
                              │
                     Spring Data JPA
                              │
                 ┌────────────▼────────────┐
                 │      PostgreSQL         │
                 │                         │
                 │ Users, Incidents,       │
                 │ Assignments, SLAs,      │
                 │ Notifications, Audit    │
                 └─────────────────────────┘