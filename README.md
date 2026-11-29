# CredVault — ELEVATE SDE Task 2

Certificate Issuing & Verification Platform. A responsive frontend-only prototype using HTML, CSS, JavaScript and inline SVG. No backend, database, or dependencies. Browser localStorage retains demo records; sessionStorage holds mock admin login. Do not use real personal information or treat mock authentication as secure.

## Run locally

Install Node.js 18+ and open this folder in VS Code. Run `npm run dev` and open http://localhost:5173. The Node script serves static frontend files and supports direct page URLs; it provides no API or backend business logic.

## Demo data

- Admin: `admin` / `admin`
- Track: `APP-0001` (Pending), `APP-0002` (Approved), `APP-0003` (Rejected)
- Verify: `CERT-0001` (Valid), `CERT-0002` (Revoked)
- New requests receive unique IDs. Issue creates a certificate, Reject updates application status, Revoke updates certificate status. Clear site storage to reset.
- All 28 Indian states and 8 union territories are included.

## Page screenshots

### Home

![Home](screenshots/home.png)

### Request Certificate

![Request Certificate](screenshots/request.png)

### Track Application

![Track Application](screenshots/track.png)

### Verify Certificate

![Verify Certificate](screenshots/verify.png)

### Admin Login

![Admin Login](screenshots/admin-login.png)

### Admin Applications

![Admin Applications](screenshots/admin-applications.png)

### Admin Certificates

![Admin Certificates](screenshots/admin-certificates.png)

## Submission

Create a GitHub repository named `ELEVATE-SDE-Task-2` (SRS naming). Push all files including screenshots and submit the repository URL.
