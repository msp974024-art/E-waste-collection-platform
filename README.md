[ecocycle_readme.md](https://github.com/user-attachments/files/35621640/ecocycle_readme.md)
# ♻️ EcoCycle — E-Waste Collection Platform (MERN MVP)

**EcoCycle** is a web-based e-waste collection and resource recovery platform designed to prevent toxic heavy metals (lead, cadmium, and mercury) from entering landfills. Users can schedule certified doorstep e-waste pickups, receive instant reward estimates, and track their environmental impact in real time.

Currently built as a standalone, single-file frontend prototype, EcoCycle is structured for seamless migration into a full **MERN (MongoDB, Express, React, Node.js)** stack application.

---

## ✨ Key Features

- **Live Environmental Impact Dashboard:** Dynamically tracks and updates:
  - Total $\text{CO}_2$ emissions prevented (in kg)
  - Toxic heavy metals diverted from soil (in kg)
  - Total number of electronic devices safely recycled
- **Interactive Doorstep Pickup Scheduler:** Captures user contact info, pickup address, device category, condition, quantity, and preferred pickup date (auto-defaults to the next day).
- **Real-Time Impact & Payout Estimator:** Automatically computes estimated $\text{CO}_2$ savings and INR (`₹`) reward payouts as users adjust device type, condition, and quantity.
- **Live Pickup Request Queue:** Simulates a live MongoDB feed (`GET /api/pickups`) by dynamically prepending newly submitted pickup requests with status badges and metadata.
- **Data Security Assurance:** Highlights NIST 800-88 compliant data destruction protocols for all collected storage devices.

---

## 🛠️ Tech Stack

### Current Prototype
- **Markup:** HTML5
- **Styling:** Tailwind CSS (via CDN)
- **Logic:** Vanilla JavaScript (DOM manipulation & client-side state)

### Target Full-Stack Architecture (MERN)
- **Frontend:** React.js + Axios + Tailwind CSS
- **Backend:** Node.js + Express.js
- **Database:** MongoDB (Mongoose ODM)

---

## 📊 Estimation Formula

The platform calculates estimated payouts and carbon savings on the fly using the following base values and condition multipliers:

| Device Category | Base $\text{CO}_2$ Saved (kg) | Base Value (`₹`) |
| :--- | :---: | :---: |
| **Laptop / PC** | 35 kg | ₹800 |
| **Smartphone / Tablet** | 12 kg | ₹300 |
| **Home Appliance (TV/Fridge)** | 50 kg | ₹600 |
| **Cables / Chargers / Misc** | 5 kg | ₹100 |

**Condition Multipliers (applied to Payout):**
- **Working (Refurbishable):** $1.5\times$
- **Damaged / Broken Screen:** $1.0\times$
- **Dead / Scrap Only:** $0.5\times$

**Calculations:**
$$\text{Total } \text{CO}_2 \text{ Saved} = \text{Base } \text{CO}_2 \times \text{Quantity}$$

$$\text{Estimated Payout} = \text{Base Value} \times \text{Condition Multiplier} \times \text{Quantity}$$

$$\text{Toxins Diverted (per submission)} = \text{Quantity} \times 0.4 \text{ kg}$$

---

## 🚀 Getting Started

Since the current version is a zero-build single-file prototype, you can run it immediately in any modern web browser:

1. **Clone or Download** the repository:
   ```bash
   git clone https://github.com/your-username/ecocycle-ewaste.git
   cd ecocycle-ewaste
   ```
2. **Rename the HTML file** (optional, if currently named `index.html.html`):
   ```bash
   mv index.html.html index.html
   ```
3. **Open in Browser:**
   Double-click `index.html` or serve it locally using VS Code Live Server or Python:
   ```bash
   python3 -m http.server 8000
   ```
   Then visit `http://localhost:8000`.

---

## 🔌 Planned API Endpoints (MERN Migration)

The frontend form and live feed are pre-mapped to the following RESTful endpoints for backend integration:

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/pickups` | Fetch all scheduled e-waste pickup requests from MongoDB |
| `POST` | `/api/pickups` | Submit a new pickup request and persist it to the database |

### Sample `POST /api/pickups` Payload
```json
{
  "userName": "Praveen Kumar M.S",
  "userPhone": "+91 98765 43210",
  "pickupAddress": "Anna Nagar, Madurai",
  "deviceLabel": "Laptop / PC",
  "conditionLabel": "Damaged",
  "quantity": 2,
  "pickupDate": "2026-12-01",
  "co2SavedKg": 70,
  "estimatedPayout": 1600,
  "status": "Scheduled"
}
```

---

## 🗺️ Roadmap

- [x] Responsive UI with Tailwind CSS
- [x] Live $\text{CO}_2$ and payout calculator
- [x] Dynamic dashboard counters and simulated request feed
- [ ] Migrate frontend to React (`useState` / `useEffect` + Axios)
- [ ] Build Express.js & MongoDB backend with Mongoose schemas
- [ ] Add user authentication (JWT) and admin/recycler status updates
- [ ] Generate downloadable NIST 800-88 Data Destruction & Recycling Certificates

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
