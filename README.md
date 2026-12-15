![ SomnoPulse ](.github/cover.svg)

# SomnoPulse

Explore how sleep habits and questionnaire responses affect a prototype sleep assessment.

[inferenceEngine.js](server/services/inferenceEngine.js) · [predict.js](server/routes/predict.js) · [api.test.js](server/tests/api.test.js)

## Getting oriented

Use synthetic entries to compare the browser and server results. This educational prototype has no established clinical accuracy.

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18.0.0 or higher recommended)
- Modern web browser (Chrome, Edge, Firefox, Safari)

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/tamim-shadman/somnopulse-sleep-assessment.git
   cd somnopulse-sleep-assessment
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the production server:**
   ```bash
   npm start
   ```
   Open `http://localhost:3000` in your browser.

4. **Run in development watch mode:**
   ```bash
   npm run dev
   ```

5. **Static / Offline Mode:**
   If running without Node.js, you can directly open `Index.html` or `prediction.html` in any modern web browser. The integrated client-side inference engine automatically handles all assessments offline with 0ms latency.

---

## API Reference

### 1. Predict Sleep Disorder
- **URL:** `/api/predict` (also aliased to legacy `/predict_sleep_disorder`)
- **Method:** `POST`
- **Content-Type:** `application/json`

#### Request Payload
```json
{
  "age": 28,
  "sleep_duration": 8.0,
  "quality_of_sleep": 9,
  "physical_activity_level": 70,
  "stress_level": 3,
  "heart_rate": 64,
  "daily_steps": 8500,
  "gender": "Male",
  "occupation": "Software Engineer",
  "bmi_category": "Normal weight",
  "blood_pressure": "118/76"
}
```

#### Response (200 OK)
```json
{
  "success": true,
  "assessmentId": "asm_m1v9z9",
  "sleep_disorder": 0,
  "label": "Healthy Sleep Routine",
  "severity": "Low Disorder Risk",
  "sleepScore": 92,
  "probabilities": {
    "healthy": 82,
    "insomnia": 10,
    "sleep_apnea": 8
  },
  "biomarkers": {
    "bloodPressure": {
      "systolic": 118,
      "diastolic": 76,
      "category": "Normal",
      "meanArterialPressure": 90,
      "pulsePressure": 42
    },
    "bmiCategory": "Normal weight",
    "heartRate": 64,
    "sleepDuration": 8,
    "stressLevel": 3,
    "sleepQuality": 9
  },
  "riskFactors": [],
  "positiveFactors": [
    "Optimal arterial blood pressure within recommended physiological range.",
    "Healthy BMI lowers upper airway resistance and cardiopulmonary strain."
  ],
  "recommendations": [
    {
      "title": "Maintain Circadian Regularity",
      "detail": "Preserve consistent sleep and wake times within a ±30 minute window.",
      "priority": "Low"
    }
  ],
  "calculatedAt": "2026-10-18T13:00:00.000Z"
}
```

### 2. Clinical Benchmark Presets
- **URL:** `/api/predict/presets`
- **Method:** `GET`
- **Description:** Returns calibrated clinical test profiles for instant 1-click evaluation.

### 3. Population Analytics & Telemetry
- **URL:** `/api/analytics`
- **Method:** `GET`
- **Description:** Returns aggregate disorder distribution and population averages.

### 4. Sleep Medicine Clinics Directory
- **URL:** `/api/clinics?lat=40.7128&lng=-74.0060`
- **Method:** `GET`
- **Description:** Returns accredited sleep disorder centers sorted by Haversine distance.

### 5. System Health & Telemetry
- **URL:** `/api/health`
- **Method:** `GET`
- **Description:** Server memory usage, uptime, and deployment status.

---

## Test the API

Run `npm test` in a development checkout.

## Data handling

Use synthetic entries. Review [the persistence layer](server/services/db.js) before saving any assessments.

## License & Authors

This project is licensed under the **Apache License 2.0**. See the [LICENSE](LICENSE) file for complete details.

**Development & Architectural Engineering:**
**Backbencher's Binary Solution**
📧 `backbenchersbinarysolution@gmail.com`
