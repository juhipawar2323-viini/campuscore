# CampusCore REST API Documentation

Base URL: `http://localhost:5000/api`  
Authentication: `Authorization: Bearer <jwt_token>`

## Health
- `GET /health` — Service & database configuration status.

## Authentication (`/auth`)
- `POST /auth/register` — Register `student` or `faculty` (Bcrypt hashed password, email verification token).
- `POST /auth/login` — Login via college email or student roll number.
- `POST /auth/verify-email` — Verify email with token.
- `POST /auth/resend-verification` — Auth required. Generates new verification token.
- `POST /auth/forgot-password` — Sends password reset link.
- `POST /auth/reset-password` — Resets password using token.
- `GET /auth/me` — Fetch authenticated profile.
- `PUT /auth/profile` — Update full name, phone, bio, avatar.
- `POST /auth/change-password` — Change password with current password check.

## Academic & Admin (`/academic`)
- `GET /academic/reference` — Public lookup for departments, courses, semesters, subjects.
- `POST /academic/departments` — Admin only.
- `POST /academic/courses` — Admin only.
- `POST /academic/subjects` — Admin only.
- `POST /academic/faculty-assignments` — Admin only.
- `GET /academic/my-subjects` — Faculty/Admin assigned subjects.
- `GET /academic/subjects/:subjectId/students` — Assigned Faculty/Admin enrolled student list.
- `GET /academic/users` | `POST /academic/users` | `PATCH /academic/users/:userId` — Admin user provisioning & role management.

## Dashboards (`/dashboard`)
- `GET /dashboard/student` — Aggregated student companion dashboard (dynamic attendance, today's timetable, pending assignments, exams, notices, events, hackathons, live buses).
- `GET /dashboard/faculty` — Faculty assigned subjects, schedule, ungraded submissions.
- `GET /dashboard/admin` — Institutional KPIs, department attendance, live buses, audit logs.

## Video Lectures (`/lectures`)
- `GET /lectures` — Filter by `subjectId`, `semesterId`, `facultyId`, `status`, `search`. Includes Green (`completed`), Blue (`in_progress`), Grey (`not_started`) progress.
- `GET /lectures/:lectureId` — Lecture details, progress, notes, bookmark state.
- `GET /lectures/:lectureId/download` — Signed PDF URL (checks `allow_pdf_download`).
- `POST /lectures` — Assigned Faculty/Admin.
- `PUT /lectures/:lectureId/progress` — Save playback position and compute completion status.
- `POST /lectures/:lectureId/notes` | `DELETE /lectures/notes/:noteId` — Student personal timestamped notes.
- `POST /lectures/bookmarks/toggle` — Bookmark toggle for lectures or materials.

## Study Materials (`/materials`)
- `GET /materials` — Search & filter PDFs, PPTs, notes, documents, references, PYQs.
- `GET /materials/:materialId/access?mode=preview|download` — Signed Supabase Storage URL (enforces `is_downloadable`).
- `POST /materials` — Assigned Faculty/Admin upload to Supabase Storage.
- `DELETE /materials/:materialId` — Assigned Faculty/Admin delete.

## Attendance (`/attendance`)
- `GET /attendance/my` — Dynamic overall, subject-wise, monthly report, and history.
- `GET /attendance/sessions` | `POST /attendance/sessions` — Faculty/Admin session creation & marking.
- `GET /attendance/sessions/:sessionId/records` | `PATCH /attendance/records/:recordId` — View & edit authorized records.
- `GET /attendance/admin/report?format=csv` — Admin department/student report & CSV export.

## Timetable (`/timetable`)
- `GET /timetable` — Filter by department, semester, section, dayOfWeek.
- `POST /timetable` | `PUT /timetable/:slotId` | `DELETE /timetable/:slotId` — Staff management + change notifications.

## Assignments & Examinations (`/academics`)
- `GET /academics/assignments` | `POST /academics/assignments`
- `POST /academics/assignments/:assignmentId/submit` — Student submission upload.
- `GET /academics/assignments/:assignmentId/submissions` | `PATCH /academics/submissions/:submissionId/grade`
- `GET /academics/examinations` | `POST /academics/examinations`
- `GET /academics/results` | `POST /academics/results`

## Events & Hackathons (`/campus`)
- `GET /campus/events` | `POST /campus/events` | `POST /campus/events/:eventId/register`
- `GET /campus/hackathons` | `POST /campus/hackathons` | `POST /campus/hackathons/:hackathonId/register` | `PATCH /campus/hackathons/:hackathonId/results`

## Live Bus Tracking (`/bus`)
- `GET /bus` — Buses, routes, stops, live coordinates, Haversine ETA when active.
- `GET /bus/driver/me` | `POST /bus/driver/location` | `POST /bus/driver/stop` — Driver GPS broadcast.
- `POST /bus/buses` | `POST /bus/drivers` | `POST /bus/routes` | `POST /bus/stops` — Admin fleet management.

## Official Application Generator (`/applications`)
- `GET /applications/templates` — 10 official application templates.
- `GET /applications` | `POST /applications` | `PATCH /applications/:applicationId/review`

## Notifications & Additional Modules (`/modules`)
- Notifications: `GET /modules/notifications`, `PATCH /modules/notifications/:id/read`, `PATCH /modules/notifications/read-all`
- Announcements: `GET /modules/announcements`, `POST /modules/announcements`
- Calendar: `GET /modules/calendar`, `POST /modules/calendar`
- Lost & Found: `GET /modules/lost-and-found`, `POST /modules/lost-and-found`, `PATCH /modules/lost-and-found/:id/resolve`
- Feedback: `GET /modules/feedback`, `POST /modules/feedback`
- Helpdesk: `GET /modules/helpdesk`, `POST /modules/helpdesk`, `PATCH /modules/helpdesk/:id`
- Placements: `GET /modules/placements`, `POST /modules/placements`
- Study Planner: `GET /modules/planner`, `POST /modules/planner`, `PATCH /modules/planner/:id`, `DELETE /modules/planner/:id`
- Task Manager: `GET /modules/tasks`, `POST /modules/tasks`, `PATCH /modules/tasks/:id`, `DELETE /modules/tasks/:id`
- Resource Library: `GET /modules/resources`, `POST /modules/resources`
- Audit Logs: `GET /modules/audit-logs` (Admin only)
