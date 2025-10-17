# GradeVue — StudentVUE-style Grade Reader (GitHub Pages)
- Sleek UI and **simple Sign-In** (district URL + username/password for future proxy use)
- **Data Tools** page to import StudentVUE JSON/XML and normalize it
- Gradebook merges **Schedule + Gradebook** so 7–9 classes show with the correct teacher

## How GradeVue (real one) does it
Open-source projects like **GradeVue** host a server (Vercel, Bun) that talks to StudentVUE’s SOAP API, then the web app reads JSON from that server. See their repo and the StudentVUE community libs:
- GradeVue repo (Vercel/Bun): gradevue.org, github.com/PurelyAnecdotal/gradevue
- StudentVUE libraries: StudentVue.js / StudentVue.py

This project is static—safe for GitHub Pages—so it uses demo/imported data. To use live data, add a tiny proxy that returns the normalized JSON documented below.

## Normalized schema keys
student, schedule, schoolInfo, reportCard, documents, courseHistory, courseRequests, tests, mail, flexSchedule, calendar, attendance, gradebook, assignments, classNotes
