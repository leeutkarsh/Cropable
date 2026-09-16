# Detection Result Integration

### 1. JSON File

The JSON contains all the detection/result data.

**Frontend should:**

* Receive/read the JSON.
* Extract the required fields from it.
* Show the extracted values in the **Dashboard / Result Corner**.
* The `explanation` field will contain Markdown content — render it directly as Markdown.

### 2. Annotation Image

The annotation image shows **where the disease was detected** on the input image.

**Frontend should:**

* Display the annotation image in the result section.
* No additional processing is required.

---

## Input

### JSON

```json
{
  "Disease/Pest Type": "disease",
  "Disease/Pest Category": "rice",
  "Address": "Bhopal, Madhya Pradesh, India",
  "Soil Type": "clayey",
  "Disease Name": "Rice Blast",
  "Disease Confidence": 90.26,
  "Temperature": 24.7,
  "Humidity": 82,
  "Soil Nitrogen Level": "Low",
  "Soil Phosphorus Level": "Mid",
  "Soil Potassium Level": "High",
  "Soil pH Level": "Mid",
  "Fertilizer Recommendation": {
    "fertilizer": "Urea"
  },
  "Risk Score": 0.56,
  "Soil Temperature": 23.7,
  "Soil Moisture": 0.435,
  "Rainfall": 2.3,
  "Units": {
    "temperature_2m": "°C",
    "relative_humidity_2m": "%",
    "soil_temperature_0cm": "°C",
    "soil_moisture_0_to_1cm": "m³/m³",
    "rain": "mm"
  },
  "Explanation": "## 🌾 Rice Blast Detection\n\n### 1. Detection Result\nThe system has detected **Rice Blast**, a fungal disease that commonly affects rice crops. The model confidence is **90.26%**, indicating a strong visual match between the detected symptoms and the learned Rice Blast patterns.\n\n### 2. Current Environmental Conditions\nThe current environmental conditions are favorable for disease development:\n\n| Parameter | Value | Interpretation |\n|---|---:|---|\n| Temperature | **24.7°C** | Moderate temperature suitable for fungal activity |\n| Humidity | **82%** | High humidity can increase blast development risk |\n| Rainfall | **2.3 mm** | Moisture can support fungal activity and infection |\n| Soil Temperature | **23.7°C** | Suitable for continued pathogen activity |\n| Soil Moisture | **0.435 m³/m³** | Indicates relatively moist soil conditions |\n\nThe combination of **moderate temperature and high humidity** creates an environment that can support the spread of Rice Blast, especially when leaf surfaces remain wet for extended periods.\n\n### 3. Soil & Nutrient Status\nThe soil analysis indicates:\n\n- **Nitrogen: Low** — may reduce overall plant vigor and growth.\n- **Phosphorus: Mid** — appears to be within a moderate range.\n- **Potassium: High** — indicates sufficient potassium availability.\n- **pH: Mid** — the soil is in a moderate pH range suitable for rice cultivation.\n\nThe main nutrient concern identified by the system is the **low nitrogen level**.\n\n### 4. Fertilizer Recommendation\nThe system recommends **Urea** as the fertilizer because it is a nitrogen source and can help address the detected nitrogen deficiency.\n\nFor practical crop management, nitrogen application should be balanced rather than excessive, since overly high nitrogen availability can sometimes increase crop susceptibility to certain fungal diseases.\n\n### 5. Risk Assessment\nThe current **Risk Score is 0.56**, representing a moderate disease-risk level according to the system's composite assessment.\n\nThis score considers the detected disease together with environmental and soil-related conditions. The relatively high humidity and suitable temperature contribute to the risk, while other factors can influence the final severity in the field.\n\n### 6. Recommended Actions\n**Monitor:** Inspect the affected plants and surrounding crop area for visible Rice Blast symptoms.\n\n**Maintain balanced nutrition:** Address the low nitrogen level using the recommended fertilizer while avoiding excessive nitrogen application.\n\n**Monitor moisture:** Keep track of irrigation, rainfall, and prolonged leaf wetness because humid conditions can favor fungal development.\n\n**Continue scouting:** Regular field observations can help determine whether the disease is spreading or remaining localized.\n\n### 7. Summary\nThe system identifies **Rice Blast with 90.26% confidence**. Current conditions in the analyzed location — **24.7°C temperature, 82% humidity, 2.3 mm rainfall, and moist soil** — are supportive of fungal disease development. The soil analysis also indicates **low nitrogen**, leading to a **Urea recommendation**.\n\n> **Note:** This is an AI-based screening result intended to assist with early detection and monitoring. Field verification should be performed before taking major crop-treatment decisions."
}
```

### Annotation Image

[click here !](https://www.dropbox.com/scl/fi/qupaorb9l8ki0h45rf1pq/test.jpg?rlkey=1o352evyz2pqwylejyer8a4yl&st=rugawxd5&dl=0)
