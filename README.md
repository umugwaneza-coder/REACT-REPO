# B&A Advocates - React version (no database)

A React single-page version of the B&A Advocates site. There is **no back end and no database**:
the sample data comes from `public/data.json`, and anything a user adds (accounts, bookings)
is kept in the browser (`localStorage`) on that computer only.

## Run it
    npm install
    npm run dev          # opens http://localhost:5173

## Build it (for XAMPP)
    npm run build        # creates the dist/ folder
    copy the contents of dist/ into C:\xampp\htdocs\ba-react\
    open http://localhost/ba-react/

## Accounts
The ready-made accounts are listed in `public/data.json`. You can also create your own on the
Register page.

## Pages
Home, About, Contact (consultation + feedback forms), Client portal, Staff portal, Register,
and a Dashboard that shows cases, invoices and documents for the logged-in user.
