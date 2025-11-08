# Priory SmartShift Dashboard

This is a full‑featured React dashboard for the **Priory SmartShift** project.
It supports authentication, role‑based navigation and a staff self‑service
portal in addition to the administrative functions.  Administrators and
managers can view and manage shifts, staff and wellbeing analytics, while
staff can log in to accept or decline shifts, view their upcoming schedule
and track their wellbeing history.  The dashboard is implemented using
React loaded from a CDN, Tailwind CSS for styling and Chart.js for data
visualisation.  It connects to the backend API described in the
accompanying backend project.

## Features

* **Authentication** – Users can register, log in and log out.  JWT
  tokens are stored in localStorage and attached to all API requests.
* **Role‑based Navigation** – The sidebar automatically shows pages
  appropriate for the user's role (`admin`, `manager` or `staff`).
* **Dashboard** – Displays cards summarising the number of open and
  filled shifts and the average wellbeing score for today.
* **Shifts** – Lists all shifts with filters for ward, status and role.
  Admins and managers can mark a shift as filled; staff see available
  shifts on their own portal.
* **Staff Directory** – Lists staff members and their latest wellbeing
  scores.  Visible only to admins and managers.
* **Staff Portal** – Staff can view and accept available shifts, see
  their accepted shifts, cumulative hours, upcoming schedule and
  wellbeing history.
* **Wellbeing Analytics** – Lets you send a sample message to the
  `/api/wellbeing/analyze` endpoint and view the tone summary and score.
  Displays synthetic weekly sentiment data and today's AI wellbeing
  summaries.
* **Payroll** – Administrators and managers can view payroll records,
  generate new records for completed shifts and export them as CSV or PDF.
  Staff users can view their most recent pay slip and download it as a PDF
  from the **My Pay** page.
* **Performance Analytics** – Shows daily averages of wellbeing and
  punctuality by ward as a line chart and displays cost per ward via a bar
  chart.  Helps managers and HR visualise workforce health and cost trends.
* **Reports** – Generates a CSV or PDF report of the current shift data
  (admins and managers only).
* **Predictive Analytics** – Admins and managers can view 7‑day forecasts
  for open shifts, see burnout risk alerts and projected costs, run
  simple staffing change simulations via a “digital twin” form, and
  read AI‑generated recommendations.  The predictive tab pulls data
  from the `/api/{orgId}/ai/predict`, `/api/{orgId}/ai/simulate` and
  `/api/{orgId}/ai/insight` endpoints.
* **Profile** – Shows the logged‑in user's name, email and role.

## Getting Started

Because this dashboard is built using CDN imports rather than a local
build tool, there is no need to run `npm install` or compile anything.
You can run it in two ways:

1. **Serve locally with a simple HTTP server**

   ```bash
   cd priory-smartshift-dashboard
   python3 -m http.server 5500
   ```

   Then open `http://localhost:5500/index.html` in your browser.  The
   dashboard expects your backend to be running on `http://localhost:3000`.
   If your backend is hosted elsewhere, edit the `BASE_URL` constant
   near the top of `index.html` to point at your deployed API.  In
   multi‑tenant mode, the dashboard extracts the organisation subdomain
   from `window.location.hostname` and prefixes API calls with
   `/api/{orgId}`.  For local testing you can set your hosts file to
   map subdomains to localhost (e.g. `priory.localhost`).

2. **Deploy to a static host**

   Upload the contents of `priory-smartshift-dashboard` to a service like
   Netlify, Vercel or GitHub Pages.  Be sure to set the `BASE_URL` in
   `index.html` to point at your deployed backend API (e.g.
   `https://api.smartshift.app`).  In a multi‑tenant deployment you will
   configure DNS so that each organisation has its own subdomain
   (e.g. `priory.smartshift.app`, `elysium.smartshift.app`).  The same
   dashboard code runs on every subdomain but sends API requests to
   `/api/{orgId}` based on the subdomain.  Since everything is
   client‑side, no build step is required.

## Customisation

* **Styling** – Tailwind CSS is loaded via CDN.  You can customise the
  colour palette or extend styles by adding classes or writing custom CSS.
* **Charts** – The wellbeing page uses Chart.js directly.  To add more
  complex charts or use Recharts instead, load the appropriate library
  from a CDN and modify the charting code.
* **Authentication** – The dashboard already includes a basic
  registration and login flow that stores JWT tokens in localStorage
  and attaches them to API requests.  If you integrate a real
  authentication system, adjust the `/api/auth/*` endpoints and token
  handling accordingly.

## Note on CORS

The backend server has been configured to allow cross‑origin requests.  If
you host the dashboard and backend on different domains, ensure that the
backend’s `Access-Control-Allow-Origin` header is set appropriately.