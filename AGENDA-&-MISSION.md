# 🌿 Project: Dhaka Park Ease

> **"Reclaiming the city's lungs, one byte at a time."**

---

## 👁️ Vision
**To transform Dhaka into a city where every citizen—regardless of age, gender, or ability—can effortlessly locate, access, and enjoy safe green spaces.**

We envision a digital ecosystem that bridges the gap between the people of Dhaka and their public spaces, fostering a culture of community ownership, safety, and environmental stewardship through open technology.

---

## 🚀 Mission
**Dhaka Park Ease** aims to build the most comprehensive, community-driven open-source platform for Dhaka’s public spaces. By leveraging open data, crowdsourcing, and civic technology, we strive to:

1.  **Democratize Information:** Make critical information about park amenities, hours, and accessibility instantly available.
2.  **Enhance Safety:** Empower women, children, and families with real-time safety data and "green routes."
3.  **Promote Accountability:** Create a feedback loop between citizens and authorities (DNCC/DSCC) regarding maintenance and encroachment.

---

## 🚩 The Problem
Dhaka is one of the most densely populated cities in the world. While efforts are being made to restore parks, citizens face significant hurdles:

*   **Invisibility:** Citizens often don't know about smaller neighborhood parks or the specific amenities they offer (e.g., *Is there a functioning toilet? Is there a walking track?*).
*   **Accessibility & Safety Barriers:** Lack of data on wheelchair accessibility or safety levels (lighting, security guards) deters women and the elderly from visiting.
*   **Maintenance Gaps:** Broken equipment and waste issues often go unreported due to a lack of centralized feedback channels.

---

## 💡 The Solution: Dhaka Park Ease Platform
We are building a Progressive Web App (PWA) and API that aggregates data on all public spaces in Dhaka.

### Key Features (The "Ease" Factor)
*   **🔍 Smart Finder:** Filter parks not just by location, but by **"Mood"** (Jogging, Family Picnic, Quiet Reading) and **Amenities** (Prayer Space, Kids Zone, Clean Water).
*   **🛡️ Pink Zone Ratings:** A crowdsourced safety rating specifically for women and children, indicating well-lit areas and peak family hours.
*   **♿ Access for All:** Detailed tagging for wheelchair ramps, paved paths, and elderly-friendly seating.
*   **📢 Citizen Watch:** A simple "Snap & Report" feature to log broken benches or waste.

---

## 📅 The Agenda (Roadmap)

### Phase 1: Foundation & Data (Months 1-3)
*   **Goal:** Map 100% of major and minor parks in North and South Dhaka.
*   **Key Actions:**
    *   [ ] Scrape and clean existing data from OpenStreetMap (OSM) and Google Places.
    *   [ ] Launch the **"Parkathon"**: A community event where contributors visit parks to verify amenities.
    *   [ ] Establish the `Park Schema` (JSON standard for park data).

### Phase 2: Platform Development (Months 4-6)
*   **Goal:** Launch the MVP (Minimum Viable Product) for web and mobile.
*   **Key Actions:**
    *   [ ] Develop the interactive map interface using Leaflet/Mapbox.
    *   [ ] Implement user authentication for reviews and safety ratings.
    *   [ ] Build the backend API to serve park data to third-party developers.

### Phase 3: Community & Integration (Months 7-12)
*   **Goal:** User adoption and civic integration.
*   **Key Actions:**
    *   [ ] **"Green Gamification":** Badges for users who visit new parks or report issues.
    *   [ ] **Civic API Hook:** Attempt integration with existing city apps (e.g., *Shobar Dhaka*) to forward maintenance reports directly to authorities.
    *   [ ] **Events Module:** Allow local communities to list morning yoga sessions, cleanup drives, or art festivals.

---

## 🛠 Tech Stack

| Component | Technology |
| :--- | :--- |
| **Frontend** | React.js / Next.js (SSR for SEO) |
| **Mapping** | Mapbox GL JS or Leaflet |
| **Backend** | Node.js (Express) |
| **Database** | PostgreSQL (PostGIS for geospatial data) |
| **Data Source** | OpenStreetMap (OSM) + Crowdsourcing |

---

## 🤝 How to Contribute

We need more than just code. We need **Urban Explorers**!

1.  **💻 Developers:** Check the `Issues` tab for `good first issue` tags. We need help with the map UI and API endpoints.
2.  **🎨 Designers:** Help us create an interface that is friendly for non-tech-savvy users.
3.  **📸 Data Scouts:** Don't code? No problem. Go to your local park, take photos, and update the amenities list in our database.

### License
This project is licensed under the **MIT License**.