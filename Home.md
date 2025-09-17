
<img width="551" height="632" alt="o2" src="https://github.com/user-attachments/assets/290b7f89-bc3a-427e-a1ac-16215c859420" />
Welcome to the stmlab-week4 wiki!
Dhaka Parking System – Design Document

1. Team & Title
Project Title: Dhaka ParkEase


Team: Subhana, Taufik, Naiem ,Raiyan, Authority ,Murad


2. Overview
Goal: Cross-platform app (Android/iOS) to find, book, and pay for parking in Dhaka.


Style: Map-based UI; green = available, red = occupied. Audio limited to booking and alert tones.


3. Project Flow
. Driver Flows

D1: Discover → Book → Pay
Open App → Map/List → Spot Details → Duration & Price → Pay → QR Confirmed

D2: Arrive → Check-In → Exit
Arrive → Scan QR → Session Active → Extend/Exit → Final Charges → Receipt

2. Owner Flows

O1: Create Listing → Publish
Owner Dashboard → Add Spot → Set Rules/Pricing → Preview → Submit → Approved → Live

O2: Monitor → Adjust → Payout
Dashboard → View Bookings → Adjust Availability/Pricing → View Earnings → Request Payout

3. Attendant Flows

A1: Check-In (Entry)
Attendant Dashboard → Scan QR → Validate → Start Session → Gate Open

A2: End Session → Close
Active Sessions → Select Booking → Notes/Photos → End Session → Finalize Charges → Close/Escalate
4. User Interface
Main Map:


Live map with user location


Parking spots as pins (green/red)


Search bar + profile button


Tap pin → spot card (price, details)



5. Usage
Booking Mechanic:


Action: Choose spot + duration → confirm payment


Result: Spot marked “occupied,” session countdown starts


6. Assets
Images: Logo, map pins (2 states), icons (profile, search, timer)


Sounds: success_chime.mp3, warning_alert.mp3




