# Dayflow Frontend Implementation Plan

## Overview

This document defines the complete frontend implementation strategy for Dayflow HRMS.

**Core Principle:** ZERO application JavaScript. All interactivity through HTMX + server-rendered HTML.

---

## 1. Route Map

### Public Routes
| Route | Template | Description |
|-------|----------|-------------|
| `/` | `auth/landing.html` | Landing page |
| `/login` | `auth/login.html` | Sign in |
| `/register` | `auth/register.html` | Sign up |
| `/verify-email` | `auth/verify_email.html` | Email verification |

### Employee Routes
| Route | Template | Description |
|-------|----------|-------------|
| `/employee/dashboard` | `employee/dashboard.html` | Employee home |
| `/employee/attendance` | `employee/attendance.html` | Attendance tracking |
| `/employee/leave` | `employee/leave.html` | Leave management |
| `/employee/payroll` | `employee/payroll.html` | Salary details |
| `/employee/profile` | `employee/profile.html` | Profile management |
| `/employee/documents` | `employee/documents.html` | Document uploads |
| `/employee/notifications` | `employee/notifications.html` | Notifications inbox |

### Admin/HR Routes
| Route | Template | Description |
|-------|----------|-------------|
| `/admin/dashboard` | `admin/dashboard.html` | Organization health |
| `/admin/employees` | `admin/employees.html` | Employee directory |
| `/admin/employees/{id}` | `admin/employee_detail.html` | Employee 360° view |
| `/admin/attendance` | `admin/attendance.html` | Org attendance |
| `/admin/leave` | `admin/leave.html` | Leave management |
| `/admin/leave/{id}` | `admin/leave_detail.html` | Leave decision screen |
| `/admin/payroll` | `admin/payroll.html` | Payroll control |
| `/admin/analytics` | `admin/analytics.html` | Analytics dashboard |
| `/admin/alerts` | `admin/alerts.html` | Anomaly alerts |
| `/admin/audit` | `admin/audit.html` | Audit trail |

### Error Routes
| Route | Template | Description |
|-------|----------|-------------|
| `/403` | `errors/403.html` | Forbidden |
| `/404` | `errors/404.html` | Not found |
| `/500` | `errors/500.html` | Server error |

---

## 2. Component Map

### Base Components
- `base.html` - Master template with HTMX, Tailwind CDN
- `navbar.html` - Top navigation bar
- `sidebar.html` - Role-aware sidebar (employee/admin)
- `topbar.html` - User menu, notifications trigger

### UI Components
- `modal.html` - HTMX-loaded modal dialog
- `drawer.html` - Slide-out panel
- `toast.html` - Success/error messages
- `badge.html` - Status indicators (Present, Absent, Approved, etc.)
- `stat_card.html` - Metric display cards
- `table.html` - Reusable table pattern
- `pagination.html` - Server-side pagination
- `empty_state.html` - Empty list messaging
- `loading_state.html` - HTMX loading indicator
- `error_state.html` - Error messaging
- `timeline.html` - Activity timeline
- `calendar.html` - Calendar view (server-rendered)
- `coverage_card.html` - Coverage analysis widget
- `anomaly_card.html` - Anomaly alert card
- `employee_avatar.html` - Avatar with initials

---

## 3. HTMX Interaction Map

### Authentication
```
POST /login → redirect to dashboard
POST /register → redirect to verify-email
POST /logout → redirect to login
```

### Employee Attendance
```
POST /attendance/check-in → updated attendance card (#attendance-card)
POST /attendance/check-out → updated attendance card (#attendance-card)
GET /employee/attendance?range=week&status=PRESENT → #attendance-table
```

### Employee Leave
```
POST /leave/apply → #leave-history + #leave-balance
GET /employee/leave?type=paid → #leave-history
```

### Admin Leave Approval
```
GET /admin/leave/{id} → full decision screen
POST /admin/leave/{id}/approve → #leave-decision + toast
POST /admin/leave/{id}/reject → #leave-decision + toast
GET /admin/leave?status=pending → #leave-table
```

### Employee Directory
```
GET /admin/employees?q=alex&department=engineering&page=2 → #employee-table
GET /admin/employees/{id}/preview → #drawer
```

### Search & Filter
```
GET /admin/employees?q={query} (keyup delay:300ms) → #employee-table
GET /admin/attendance?from=&to=&status= → #attendance-table
```

### Notifications
```
POST /notifications/{id}/read → #notification-{id}
GET /employee/notifications → full list
```

---

## 4. API Dependency Map

| Frontend Action | Backend Endpoint | Method | Response |
|-----------------|------------------|--------|----------|
| Login | `/api/auth/login` | POST | Session + redirect |
| Logout | `/api/auth/logout` | POST | Redirect |
| Check-in | `/api/attendance/check-in` | POST | Updated card HTML |
| Check-out | `/api/attendance/check-out` | POST | Updated card HTML |
| Apply leave | `/api/leave/apply` | POST | Updated history HTML |
| Approve leave | `/api/leave/{id}/approve` | POST | Updated decision HTML |
| Reject leave | `/api/leave/{id}/reject` | POST | Updated decision HTML |
| Get employees | `/api/employees` | GET | Table fragment |
| Get employee | `/api/employees/{id}` | GET | Detail fragment |
| Get attendance | `/api/attendance` | GET | Table fragment |
| Get leave requests | `/api/leave/requests` | GET | Table fragment |
| Get payroll | `/api/payroll` | GET | Payroll data HTML |
| Get analytics | `/api/analytics` | GET | Chart/data fragments |
| Get alerts | `/api/alerts` | GET | Alert cards |
| Get audit log | `/api/audit` | GET | Audit table |

---

## 5. Responsive Strategy

### Desktop (≥1024px)
- Full sidebar + topbar layout
- Multi-column dashboards
- Full tables with all columns

### Tablet (768px - 1023px)
- Collapsible sidebar (CSS checkbox hack)
- Stacked stat cards
- Scrollable tables

### Mobile (<768px)
- Bottom navigation or hamburger (CSS-only)
- Single-column layouts
- Card-based views instead of tables
- Simplified forms

**No JavaScript hamburger menu.** Use:
- `<details><summary>` for mobile menu
- CSS `:checked` pseudo-class toggle
- Responsive flex/grid reordering

---

## 6. Accessibility Strategy

### Semantic HTML
- `<nav>`, `<main>`, `<aside>`, `<header>`, `<footer>`
- Proper heading hierarchy (h1 → h2 → h3)
- `<table>` with `<caption>`, `<thead>`, `<tbody>`
- `<form>` with `<label>`, `<fieldset>`, `<legend>`

### Keyboard Navigation
- Visible `:focus` styles (Tailwind `focus:ring`)
- Logical tab order
- Skip links for main content

### ARIA Attributes
- `aria-label` for icon buttons
- `aria-expanded` for collapsible sections
- `aria-live` for dynamic regions (toasts, loading states)
- `role="status"` for notifications

### Color & Contrast
- Minimum 4.5:1 contrast ratio
- Status conveyed by text + icon + color
- No color-only status indicators

---

## 7. Zero-JS Strategy

### What We Avoid
- ❌ No `.js` files (except HTMX CDN)
- ❌ No inline `<script>` tags
- ❌ No `onclick`, `onchange`, `onload` handlers
- ❌ No `javascript:` URLs
- ❌ No client-side state management
- ❌ No AJAX outside HTMX
- ❌ No charting libraries (Chart.js, etc.)

### What We Use Instead
- ✅ HTMX for all dynamic interactions
- ✅ Server-rendered HTML fragments
- ✅ CSS for visual states and animations
- ✅ Native browser behaviors (`<details>`, `<dialog>`)
- ✅ SVG charts generated server-side
- ✅ Form submissions with progressive enhancement

### Modal Without JS
```html
<!-- Trigger -->
<button hx-get="/modal-content" hx-target="#modal-container">
    Open
</button>

<!-- Container (always in DOM) -->
<div id="modal-container"></div>

<!-- Server returns -->
<div class="modal-overlay" role="dialog">
    <div class="modal-content">...</div>
</div>

<!-- CSS handles visibility via :target or class -->
```

### Drawer Without JS
```html
<!-- Trigger -->
<button hx-get="/employee/123/preview" hx-target="#drawer">
    View
</button>

<!-- Drawer container -->
<div id="drawer" class="drawer-closed"></div>

<!-- CSS transition on class change -->
```

---

## 8. Design System

### Colors (Tailwind)
```
Primary: blue-600
Success: green-600
Warning: amber-500
Danger: red-600
Neutral: gray-500
```

### Typography
```
Headings: font-semibold, tracking-tight
Body: font-normal, leading-relaxed
Mono: font-mono (for IDs, codes)
```

### Spacing Scale
```
xs: 0.25rem (4px)
sm: 0.5rem (8px)
md: 1rem (16px)
lg: 1.5rem (24px)
xl: 2rem (32px)
2xl: 3rem (48px)
```

### Status Badges
```
Present: green bg + text
Absent: red bg + text
Late: amber bg + text
Leave: blue bg + text
Pending: gray bg + text
Approved: green bg + text
Rejected: red bg + text
```

---

## 9. Implementation Order

### Phase 1: Foundation
1. `base.html` - Master template
2. `components/navbar.html`, `sidebar.html`
3. Tailwind configuration
4. HTMX setup

### Phase 2: Authentication
5. `auth/login.html`
6. `auth/register.html`
7. `auth/verify_email.html`

### Phase 3: Employee Self-Service
8. `employee/dashboard.html`
9. `employee/attendance.html`
10. `employee/leave.html`
11. `employee/payroll.html`
12. `employee/profile.html`
13. `employee/documents.html`
14. `employee/notifications.html`

### Phase 4: HR Management
15. `admin/dashboard.html`
16. `admin/employees.html`
17. `admin/employee_detail.html`
18. `admin/attendance.html`
19. `admin/leave.html`
20. `admin/leave_detail.html`
21. `admin/payroll.html`

### Phase 5: Intelligence & Analytics
22. `admin/analytics.html`
23. `admin/alerts.html`
24. `admin/audit.html`

### Phase 6: Polish
25. Error pages (403, 404, 500)
26. Loading/empty/error states
27. Responsive pass
28. Accessibility audit

---

## 10. File Structure

```
frontend/
├── templates/
│   ├── base.html
│   ├── base/
│   │   ├── navbar.html
│   │   ├── sidebar.html
│   │   └── topbar.html
│   ├── components/
│   │   ├── modal.html
│   │   ├── drawer.html
│   │   ├── toast.html
│   │   ├── badge.html
│   │   ├── stat_card.html
│   │   ├── table.html
│   │   ├── pagination.html
│   │   ├── empty_state.html
│   │   ├── loading_state.html
│   │   ├── error_state.html
│   │   ├── timeline.html
│   │   ├── calendar.html
│   │   ├── coverage_card.html
│   │   ├── anomaly_card.html
│   │   └── employee_avatar.html
│   ├── auth/
│   │   ├── landing.html
│   │   ├── login.html
│   │   ├── register.html
│   │   └── verify_email.html
│   ├── employee/
│   │   ├── dashboard.html
│   │   ├── attendance.html
│   │   ├── leave.html
│   │   ├── payroll.html
│   │   ├── profile.html
│   │   ├── documents.html
│   │   └── notifications.html
│   ├── admin/
│   │   ├── dashboard.html
│   │   ├── employees.html
│   │   ├── employee_detail.html
│   │   ├── attendance.html
│   │   ├── leave.html
│   │   ├── leave_detail.html
│   │   ├── payroll.html
│   │   ├── analytics.html
│   │   ├── alerts.html
│   │   └── audit.html
│   └── errors/
│       ├── 403.html
│       ├── 404.html
│       └── 500.html
├── static/
│   ├── css/
│   │   └── input.css
│   └── js/
│       └── (empty - no custom JS)
└── tests/
```

---

## 11. Mock Data Strategy

For development without backend, use server-side templating to inject deterministic mock data:

```python
# Pseudo-code for template context
mock_employees = [
    {"id": "EMP-1001", "name": "Alice Chen", "department": "Engineering", ...},
    {"id": "EMP-1002", "name": "Bob Smith", "department": "HR", ...},
    ...
]
```

Mock data follows real schema expectations for seamless backend integration.

---

## 12. Definition of Done

A feature is complete when:
- [ ] Page template exists
- [ ] Responsive layout verified
- [ ] Semantic HTML used
- [ ] Backend endpoint identified
- [ ] HTMX interaction functional
- [ ] Loading state implemented
- [ ] Error state implemented
- [ ] Empty state implemented
- [ ] Permissions respected
- [ ] Accessibility reasonable
- [ ] **Zero custom JavaScript**
- [ ] Visual consistency maintained

---

## 13. Final QA Checklist

Before marking frontend complete:

```bash
# Zero JS Audit
grep -r "\.js" frontend/templates/ --exclude-dir=node_modules
grep -r "<script" frontend/templates/
grep -r "onclick\|onchange\|onload" frontend/templates/
grep -r "javascript:" frontend/templates/

# Should return ONLY HTMX CDN reference
```

Expected result: Only HTMX library reference, no application JavaScript.
