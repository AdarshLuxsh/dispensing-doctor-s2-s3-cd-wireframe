# Dispensing Doctor – Schedule 2 & 3 CD Requisition (Wireframe)

Interactive HTML wireframe for the Schedule 2 & 3 controlled drug (CD) requisition process for dispensing doctors on the BNS website and in Sales SOP (BNSSOP). It matches the approved URS, FS and DS (change control CC26-0764).

**Live link:** https://adarshluxsh.github.io/dispensing-doctor-s2-s3-cd-wireframe/

## What it shows

- **Website:** Schedule tags in search and basket; the CD requisition pop-up with the approved form for the account's country (England FP10CDF pre-filled PDF; Wales WP10CDF and Scotland CDRF pre-filled details sheet); practitioner picked from the account list; signed form upload with file checks and the signer declaration; mixed orders held in full (no split); order confirmation, confirmation email and Order History.
- **Sales SOP:** CD orders held as "Pending review" with an overdue flag after 1 working day (email to the sales lead) and automatic cancellation after 5 working days ("Pending time limit reached"); order review with form preview, the authorised signatory list and six validation checks; accept and release to the UK warehouse; reject with a fixed reason; escalate to QA / RP and QA resolution; read-only Part A; decision history; CD order report with CSV download.
- **Demo user:** switch user in Sales SOP to see what a CD approver, QA / Responsible Person and other users can open and decide.

## Notes

- Local prototype only. No orders, emails or warehouse actions are sent.
- All products, prices, customers, practitioners and orders are sample data.
- Data is kept in the viewer's browser only. Refreshing the page resets the demo.
- Working days exclude weekends and England and Wales bank holidays.
- Best viewed in Chrome or Edge.
