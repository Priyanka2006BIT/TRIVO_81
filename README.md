# AI-Powered Parametric Insurance for Quick-Commerce Delivery Workers

## 1. Problem Statement

Quick-commerce delivery partners (Zepto, Blinkit, Instamart) rely on high-frequency, short-duration deliveries to earn daily income. However, external disruptions such as heavy rainfall, flooding, extreme heat, pollution, and sudden curfews can instantly halt operations in specific zones.

Unlike traditional delivery models, quick-commerce operates on ultra-fast delivery cycles (10–20 minutes), making it highly sensitive to even short-term disruptions. As a result, delivery workers experience immediate income loss without any financial safety net.

Currently, there is no system that protects gig workers from such real-time income disruptions.

---

## 2. Proposed Solution

We propose an **AI-powered parametric insurance platform** designed specifically for quick-commerce delivery workers.

Workers subscribe to a **weekly insurance plan**, and the platform continuously monitors external conditions such as weather, environmental factors, and disruptions using real-time data.

When predefined conditions are met, the system automatically:

* Detects disruption
* Identifies affected workers
* Calculates income loss
* Triggers claim
* Processes instant payout

This ensures zero manual intervention and immediate financial protection.

### Example Scenario

If heavy rainfall (>100mm) occurs in a zone for 4 hours,  
a worker who typically earns ₹100/hour loses ₹400.  

The system automatically detects this disruption, calculates the income loss, and compensates the worker accordingly through instant payout.
<img width="1916" height="928" alt="Screenshot 2026-03-20 143826" src="https://github.com/user-attachments/assets/440aa464-a111-4215-a2f0-f2891f37118d" />


---

## 3. Key Innovation (Differentiator)

### 3.1 Income Loss Estimation Engine (AI-Based)

Instead of fixed payouts, our system dynamically calculates compensation based on:

* Worker’s historical earnings
* Delivery frequency
* Time lost due to disruption
* Local demand patterns

**Formula (Simplified):**
Expected Earnings – Actual Earnings = Loss → Payout

---

### 3.2 Hyperlocal Risk Assessment

Risk is calculated at **zone-level granularity**, not city-level.

* Flood-prone zones → higher risk → higher premium
* Safe zones → lower premium

This enables accurate and fair pricing.

---

### 3.3 Demand-Supply Disruption Modeling

The system analyzes mismatch between:

* Order demand (which may increase during rain)
* Delivery capacity (which decreases during disruption)

This allows more accurate loss estimation.

---

## 4. Weekly Premium Model

Workers subscribe to a weekly plan based on risk level:

| Risk Level  | Weekly Premium | Coverage |
| ----------- | -------------- | -------- |
| Low Risk    | ₹20            | ₹500     |
| Medium Risk | ₹30            | ₹800     |
| High Risk   | ₹45            | ₹1200    |

Premium is dynamically adjusted using AI risk scoring.

### Premium Calculation Logic (AI-Based)

The weekly premium is calculated using a risk scoring model based on:

- Historical weather data of the zone (flood frequency, rainfall patterns)
- Environmental conditions (average AQI, temperature trends)
- Delivery disruption frequency in that area
- Worker’s operating hours and delivery density

**Risk Score Formula (Simplified):**
Risk Score = (Weather Risk + Pollution Risk + Disruption Frequency) / Zone Stability

Based on this score:
- Low Risk → ₹20/week
- Medium Risk → ₹30/week
- High Risk → ₹45/week

This ensures fair and adaptive pricing aligned with real-world risk.
---

## 5. Parametric Triggers

The system uses predefined thresholds:

* Rainfall > 100 mm
* Temperature > 40°C
* AQI > 300
* Curfew / zone closure

When triggered, claims are automatically initiated.

---

## 6. AI/ML Integration

### 6.1 Risk Assessment

* Dynamic premium calculation
* Predictive disruption modeling

### 6.2 Fraud Detection

* Location validation (GPS mismatch)
* Duplicate claim detection
* Anomaly detection in claims

### 6.3 Income Prediction

* Worker earning pattern analysis
* Real-time loss estimation

### Why AI is Necessary

Unlike fixed-rule systems, AI enables adaptive decision-making by continuously learning from historical patterns. This ensures more accurate premium pricing, reliable fraud detection, and precise income loss estimation tailored to each worker and location.

---

## 7. System Workflow

1. Worker registers and selects plan
2. Worker pays weekly premium
3. System monitors external conditions
4. Disruption detected
5. AI calculates income loss
6. Claim automatically generated
7. Fraud check performed
8. Instant payout processed

---

## 8. Tech Stack (Proposed)

* Frontend: React.js
* Backend: Node.js / Express
* Database: MongoDB
* APIs: Weather API, Pollution API
* Payments: Razorpay (Test Mode)

---

## 9. Deliverables

* Worker dashboard
* Admin dashboard
* Policy management system
* Automated claim system
* AI-based risk and fraud modules
* Analytics dashboard

---

## 10. Impact

This platform provides a financial safety net for gig workers, ensuring income stability during unpredictable disruptions while leveraging AI for fair pricing and automated payouts.
