# Dayflow - Human Resource Management System

**Every workday, perfectly aligned.**

## Overview

Dayflow is an intelligent HR Management and Decision-Support System that digitizes and streamlines core HR operations including:

- Employee onboarding & profile management
- Attendance tracking (daily/weekly views)
- Leave and time-off management
- Payroll visibility
- Approval workflows for admins and HR officers

## Frontend Architecture

This frontend is built following a **ZERO application JavaScript** philosophy:

### Technologies Used
- **HTML5** - Semantic markup
- **HTMX** - Client-side interactivity (only allowed JS library)
- **Tailwind CSS** - Utility-first styling
- **Server-rendered HTML templates** - All dynamic content

### What We Don't Use
- ❌ No React, Vue, Angular, Svelte
- ❌ No Alpine.js, jQuery
- ❌ No custom vanilla JavaScript
- ❌ No TypeScript
- ❌ No client-side state libraries

### Interaction Model
All interactivity is achieved through:
1. Normal HTTP navigation
2. HTML forms
3. HTMX requests (hx-get, hx-post, etc.)
4. Server-rendered HTML fragments
5. CSS for visual states

## Project Structure

```
frontend/
├── templates/
│   ├── base.html                    # Master template
│   ├── base/
│   │   ├── navbar.html              # Top navigation
│   │   └── sidebar.html             # Role-aware sidebar
│   ├── components/
│   │   ├── employee_avatar.html     # Avatar component
│   │   ├── stat_card.html           # Metric cards
│   │   ├── badge.html               # Status badges
│   │   ├── empty_state.html         # Empty list states
│   │   ├── loading_state.html       # Loading indicators
│   │   ├── coverage_card.html       # Coverage analysis
│   │   └── anomaly_card.html        # Anomaly alerts
│   ├── auth/
│   │   ├── login.html               # Sign in page
│   │   └── register.html            # Sign up page
│   ├── employee/
│   │   ├── dashboard.html           # Employee home
│   │   ├── attendance.html          # Attendance tracking
│   │   └── leave.html               # Leave management
│   ├── admin/
│   │   └── dashboard.html           # HR dashboard
│   └── errors/                      # Error pages
├── static/
│   ├── css/                         # Custom styles
│   └── js/                          # Empty (no custom JS)
└── docs/
    └── FRONTEND_IMPLEMENTATION.md   # Implementation plan
```

## User Roles

### Employee
- View personal profile
- Track attendance (check-in/check-out)
- Apply for leave
- View salary details
- Access documents

### Admin/HR Officer
- Manage employees
- Approve/reject leave requests
- View organization-wide attendance
- Handle payroll
- View analytics and reports
- Monitor anomalies and alerts

## Key Features

### Authentication
- Secure sign up/sign in
- Email verification
- Role-based access control

### Attendance
- Daily check-in/check-out via HTMX
- Weekly/monthly views
- Late arrival detection
- Filter by status

### Leave Management
- Apply for Paid/Sick/Unpaid leave
- Real-time balance display
- Leave history with status tracking
- Withdraw pending requests

### Decision Support (Admin)
- Staffing coverage analysis
- Risk assessment (GREEN/AMBER/RED)
- Attendance anomaly detection
- Conflict identification

## Design Principles

1. **Progressive Enhancement** - Works without HTMX, enhanced with it
2. **Semantic HTML** - Proper accessibility and structure
3. **Server Authority** - All validation and state on server
4. **Zero JavaScript** - No custom application JS
5. **Responsive Design** - Desktop-first, mobile-supportive

## API Contract

The frontend expects these backend endpoints:

| Action | Endpoint | Method |
|--------|----------|--------|
| Login | `/api/auth/login` | POST |
| Logout | `/api/auth/logout` | POST |
| Check-in | `/api/attendance/check-in` | POST |
| Check-out | `/api/attendance/check-out` | POST |
| Apply Leave | `/api/leave/apply` | POST |
| Approve Leave | `/api/leave/{id}/approve` | POST |
| Get Employees | `/api/employees` | GET |
| Get Analytics | `/api/analytics` | GET |

## Getting Started

### Prerequisites
- A backend server that renders the templates
- Internet connection for CDN resources (Tailwind, HTMX)

### Running Locally
1. Configure your backend to serve templates from `frontend/templates/`
2. Ensure HTMX and Tailwind CDN are accessible
3. Start your development server

## Documentation

See `docs/FRONTEND_IMPLEMENTATION.md` for detailed implementation plans including:
- Complete route map
- Component specifications
- HTMX interaction patterns
- Responsive strategy
- Accessibility guidelines

## License

© 2024 Dayflow HRMS. All rights reserved.
