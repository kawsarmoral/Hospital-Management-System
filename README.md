# MediCore — Hospital Management System

MediCore is a modern, responsive hospital management demonstration with two portals in one application: a public Customer Portal and a Hospital Management Portal for staff. It is built with HTML5, CSS3 and Vanilla JavaScript for GitHub Pages.

## Live view

Add your GitHub Pages URL here after publishing the repository.

## Special Note

```text
1. The demo username and password are for the Hospital Management Portal only.
2. Customers do not need an admin account to submit a service request.
3. This project is an educational frontend demonstration, not a live hospital booking system.
```

## Demo admin login

| **Portal** | **Username** | **Password** |
| ---------- | ------------ | ------------ |
| Hospital Management Portal | `admin` | `MediCore@2026` |

These demonstration credentials are stored in frontend JavaScript. They are visible to visitors and can be bypassed. Do not use this login to protect real hospital operations or confidential information.

## Customer Portal

- Public access without an admin account.
- Submit requests for ICU and CCU bed services.
- Request general or private cabin accommodation.
- Request OPD consultation and inpatient admission.
- Submit emergency-care enquiries.
- Request diagnostic and laboratory services.
- Request ambulance service.
- Enter patient name, phone number, email address, address and service details.
- Select a preferred date and time where applicable.
- Receive a unique request reference ID after submission.
- Look up a request using its reference ID.
- Use a responsive interface on desktop, tablet and mobile screens.

## Hospital Management Portal

- Admin username and password demonstration login.
- Incorrect-credential warning.
- Overview dashboard with total, pending, confirmed and completed request summaries.
- View service requests and customer contact details.
- Monitor ICU, CCU, cabin, OPD, ambulance and other service requests.
- Update request status to Pending, Confirmed, In Progress, Completed or Cancelled.
- View a patient directory generated from submitted requests.
- Delete demonstration requests.
- Export saved browser data as a JSON backup.
- Sign out of the management portal.

## Technology stack

| **Category** | **Technology** | **Purpose** |
| ------------ | -------------- | ----------- |
| Structure | HTML5 | Application layout and content |
| Styling | CSS3 | Responsive interface and visual design |
| Programming | Vanilla JavaScript | Form handling, dashboard and interactions |
| Browser storage | LocalStorage | Save request records in the current browser |
| Session | sessionStorage | Maintain the demo admin login for the browser session |
| Backup | JSON | Export request data |
| Fonts | Google Fonts | DM Sans and Manrope typography |
| Hosting | GitHub Pages | Publish the static website |

## Project files

```text
MediCore-Hospital-Management-System/
├── index.html
├── style.css
├── app.js
├── README.md
├── DESCRIPTION.txt
└── .nojekyll
```

## Getting started

### Requirements

- A modern web browser such as Chrome, Edge, Firefox or Safari.
- No PHP, MySQL, Node.js, package manager or backend server is required to view the demo.

### Run locally

1. Download or clone this repository.
2. Open the project folder.
3. Open `index.html` in a modern browser.

### Deploy with GitHub Pages

1. Create a new repository on GitHub.
2. Upload `index.html`, `style.css`, `app.js`, `README.md`, `DESCRIPTION.txt` and `.nojekyll` to the repository root.
3. Open the repository's **Settings**.
4. Select **Pages** from the sidebar.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select the `main` branch and the `/(root)` folder.
7. Click **Save** and wait for GitHub Pages to publish the site.
8. Add the published URL to the **Live view** section above.

## Data storage and important notes

- This edition stores service requests in the browser's LocalStorage.
- Data belongs to the current browser profile and device.
- Customer requests are not sent to a central database.
- Requests submitted by other visitors, devices or browsers will not appear in this browser's admin dashboard.
- GitHub Pages provides static website hosting; it does not run a backend or provide a central database.
- Clearing browser data can remove saved requests. Export JSON backups regularly.
- ICU, CCU, cabin, ambulance and other service submissions are request demonstrations only. They do not confirm availability, admission, transport or treatment.
- The application does not send email or SMS notifications.
- Do not enter real patient medical information or other sensitive personal data.

## Security notice

The admin username and password are included in client-side JavaScript. Anyone can inspect the source code or bypass the login. This is a visual and functional college demonstration only, not secure authentication. Do not use it for real patient records, confidential hospital operations or medical decisions. A production system requires a secure backend, server-side authentication, role-based authorization, a centralized database, encrypted communication, audit logs, backups and appropriate privacy/security controls.

## Project objectives

- Demonstrate a two-portal hospital management workflow.
- Provide a public customer-facing service request experience.
- Demonstrate staff-side request monitoring and status management.
- Practice responsive frontend development using HTML, CSS and JavaScript.
- Demonstrate browser-based data persistence and JSON export.
- Provide a static project that can be published through GitHub Pages.

## Future improvements

- Secure server-side authentication and role-based access for administrators, doctors, nurses and staff.
- Centralized database and real-time synchronization across devices.
- Live ICU, CCU, cabin and bed availability management.
- Doctor profiles, schedules and appointment management.
- Electronic Medical Records (EMR) and patient medical history.
- Prescription and pharmacy management.
- Laboratory, pathology and radiology report management.
- Operation theatre and inpatient management.
- Ambulance dispatch and emergency workflow management.
- Billing, invoices, payments and insurance management.
- Blood bank and medical inventory management.
- Staff attendance, duty rosters and payroll.
- Email and SMS confirmations, reminders and notifications.
- Advanced analytics, reports and hospital performance dashboards.
- Multi-language support and accessibility improvements.
- Automated testing, audit trails and secure data backups.

## Developer

- Developer: [Add your name]
- GitHub: [Add your GitHub profile]
- Email: [Add your email address]

## License

This project is provided for educational and demonstration purposes. No specific open-source license has been assigned.

---

Built with care using HTML, CSS and JavaScript.
