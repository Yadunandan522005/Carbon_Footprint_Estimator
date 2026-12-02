# 🌱 Carbon Footprint Estimator

### Measure. Analyze. Understand. Reduce Your Carbon Footprint.

A web-based environmental analytics application developed using **Python and Flask** to estimate greenhouse gas emissions, analyze energy consumption, identify major emission sources, and encourage sustainable practices.

## 📌 Project Overview

Carbon Footprint Estimator is designed to help individuals understand the environmental impact of their daily activities.

The application calculates greenhouse gas emissions based on electricity consumption, petrol and diesel usage, and other supported activities.

Users can upload CSV datasets or electricity bills in image/PDF format. The system extracts activity information, calculates emissions using configurable emission factors, classifies the carbon footprint into different levels, and presents the results through visual analytics and downloadable PDF reports.

The project combines data processing, environmental analytics, OCR technology, and web development to support informed environmental decision-making.

## 🎯 Project Objectives

- Estimate greenhouse gas emissions from different activities.
- Analyze electricity and fuel consumption.
- Extract electricity consumption from uploaded bills.
- Calculate emissions for multiple greenhouse gases.
- Identify activities contributing the highest emissions.
- Classify the total carbon footprint into Low, Medium, and High categories.
- Visualize emission results using interactive charts.
- Generate downloadable PDF reports.
- Encourage environmentally responsible practices.

## ✨ Key Features

### 1. Greenhouse Gas Selection
- Allows users to select the greenhouse gases included in the calculation.
- Supports CO₂, CH₄, N₂O, and SO₂.
- Uses configurable Global Warming Potential (GWP) values.

### 2. CSV Data Upload
- Supports uploading activity data through CSV files.
- Processes electricity, diesel, petrol, and fertilizer activities when corresponding emission factors are configured.
- Supports automatic column identification and column mapping.
- Validates activity quantities and measurement units.

### 3. Electricity Bill OCR
- Allows users to upload electricity bills.
- Supports JPG, JPEG, PNG, WEBP, and PDF formats.
- Extracts electricity consumption values in kWh.
- Uses local Tesseract OCR for image-based bill extraction.
- Supports text extraction from PDF documents.
- Includes an optional OCR.space integration for additional OCR processing.

### 4. Transportation Emission Analysis
- Supports manual petrol and diesel consumption entries.
- Calculates emissions based on fuel consumption.
- Includes vehicle manufacturing year and vehicle age information in the input analysis.

### 5. Multi-Gas Emission Calculation
Calculates emissions for the following gases:

| Gas | Full Form |
|---|---|
| CO₂ | Carbon Dioxide |
| CH₄ | Methane |
| N₂O | Nitrous Oxide |
| SO₂ | Sulphur Dioxide |

### 6. Emission Classification

The system classifies the calculated carbon footprint into three categories.

| Emission Level | Threshold |
|---|---|
| Low | Below 500 kg CO₂e |
| Medium | 500–2,000 kg CO₂e |
| High | Above 2,000 kg CO₂e |

The classification thresholds can be modified in the emission configuration file.

### 7. Interactive Data Visualization
- Displays total estimated carbon emissions.
- Presents gas-wise emission information.
- Identifies major contributing activities.
- Provides graphical representations of emission analysis.

### 8. Personalized Recommendations
- Provides suggestions based on the estimated emission category.
- Encourages efficient electricity consumption.
- Promotes responsible fuel usage.
- Helps users identify opportunities to reduce emissions.

### 9. PDF Report Generation
- Generates downloadable carbon footprint reports.
- Includes total CO₂-equivalent emissions.
- Provides gas-wise emission totals.
- Displays activity details and recommendations.
- Includes graphical analysis when available.

### 10. Statistics Tracking
- Tracks the number of calculations performed.
- Maintains average calculated carbon footprint.
- Stores the latest calculation timestamp.

## 🛠️ Technologies Used

| Category | Technology |
|---|---|
| Programming Language | Python |
| Backend Framework | Flask |
| Data Processing | Pandas |
| Frontend | HTML, CSS, JavaScript |
| Data Visualization | Chart.js |
| Optical Character Recognition | Tesseract OCR, Pytesseract |
| Image Processing | Pillow |
| PDF Processing | PyPDF |
| PDF Report Generation | ReportLab |
| Data Storage | JSON and CSV |
| HTTP Requests | Requests |
| Deployment Configuration | Vercel |
| Version Control | Git and GitHub |

## 🧪 Greenhouse Gases Considered

The application supports four greenhouse gas selections.

- **CO₂:** Carbon Dioxide
- **CH₄:** Methane
- **N₂O:** Nitrous Oxide
- **SO₂:** Sulphur Dioxide

The application uses Global Warming Potential values to convert supported gas emissions into CO₂-equivalent values.

## ⚙️ System Workflow

1. **Gas Selection:** The user selects the greenhouse gases to include in the calculation.
2. **Input Data:** The user uploads a CSV file, electricity bill, or enters activity information manually.
3. **Data Extraction:** The application extracts the required activity details from the uploaded file.
4. **Data Processing:** Activity quantities and measurement units are validated and normalized.
5. **Emission Calculation:** Configured emission factors are applied to calculate gas emissions.
6. **CO₂ Equivalent Calculation:** Individual gas emissions are converted using their corresponding GWP values.
7. **Emission Classification:** The total estimated footprint is categorized as Low, Medium, or High.
8. **Data Visualization:** Results are displayed through graphical representations.
9. **Recommendation Generation:** The application provides suggestions for reducing emissions.
10. **PDF Generation:** Users can download the final carbon footprint analysis report.

## 🧮 Mathematical Formulas

**1. Individual Gas Emission**

\[
E_g = Q \times EF_g
\]

Where:

- \(E_g\) = Emission of a particular gas (kg)
- \(Q\) = Activity quantity
- \(EF_g\) = Emission factor of the gas

**2. CO₂ Equivalent Calculation**

\[
CO_2e = \sum_{g}(E_g \times GWP_g)
\]

Where:

- \(E_g\) = Individual gas emission
- \(GWP_g\) = Global Warming Potential of the gas
- \(CO_2e\) = Total carbon dioxide equivalent

**3. Total Carbon Footprint**

\[
Total\ Footprint = \sum CO_2e
\]

## 📊 Emission Factors

The application maintains configurable emission factors in `emission_factors.json`.

Example default values:

| Activity | Unit | CO₂ Factor |
|---|---|---:|
| Electricity | kWh | 0.50 |
| Diesel | Liter | 2.68 |
| Petrol | Liter | 2.31 |
| Fertilizer | kg | 0.00 |

The application also maintains separate CH₄ and N₂O factors for supported activities.

*Note: These are the project's configured example factors, not universal or officially verified emission factors. Actual results depend on the selected factors and calculation methodology.*

## 📂 Project Structure

```text
Carbon_Footprint_Estimator/
│
├── app.py
│
├── emission_factors.json
├── sample.csv
├── stats.json
│
├── requirements.txt
├── .env.example
├── .gitignore
├── .python-version
│
├── uploads/
│   └── .gitkeep
│
├── results/
│   └── .gitkeep
│
├── vercel.json
│
├── README.md
├── README_LOCAL_SETUP.md
├── README_VERCEL_OCR.md
└── LOCAL_SETUP_FIX.md
```

## 🚀 Installation and Setup

### Prerequisites

Make sure you have installed:

- Python 3.12 (recommended project version)
- Visual Studio Code
- Git
- Tesseract OCR (for local electricity bill image extraction)

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/Carbon_Footprint_Estimator.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Carbon_Footprint_Estimator
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

### Step 4: Activate the Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### Step 5: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 6: Configure OCR

Install Tesseract OCR separately on your computer.

For Windows, install Tesseract OCR and ensure its executable is available in the system PATH.

For PDF text extraction, the project uses PyPDF.

The optional OCR.space integration requires an API key.

To configure it, create a `.env` file using `.env.example` as a reference and add:

```env
OCR_SPACE_API_KEY=your_api_key
```

The application can run without this optional API key, but the OCR.space fallback will not be available.

### Step 7: Run the Application

```bash
python app.py
```

### Step 8: Open in Browser

Navigate to:

```text
http://127.0.0.1:5000/
```

Your Carbon Footprint Estimator application is now ready to use.

## 📁 CSV Dataset Format

The application supports activity information through CSV files.

Recommended column structure:

| Column | Description | Example |
|---|---|---|
| source_id | Unique activity identifier | A1 |
| activity_date | Activity date | 2025-01-10 |
| activity_type | Activity category | electricity |
| quantity | Activity quantity | 150 |
| unit | Measurement unit | kWh |
| gas | Greenhouse gas | CO2 |

### Sample CSV

```csv
source_id,activity_date,activity_type,quantity,unit,gas
A1,2025-01-10,electricity,150,kWh,CO2
A2,2025-01-12,diesel,50,liter,CO2
A3,2025-01-15,fertilizer,10,kg,N2O
```

A sample dataset is also provided in `sample.csv`.

## 🌍 Applications

- Household carbon footprint estimation.
- Electricity consumption analysis.
- Transportation emission analysis.
- Environmental awareness programmes.
- Sustainable energy management.
- Green building initiatives.
- Educational and academic environmental projects.

## 🌱 Sustainable Development Goals (SDGs)

This project supports the following United Nations Sustainable Development Goals:

**SDG 7 – Affordable and Clean Energy**

Encourages awareness of electricity consumption and energy efficiency.

**SDG 11 – Sustainable Cities and Communities**

Promotes sustainable transportation and responsible resource usage.

**SDG 12 – Responsible Consumption and Production**

Encourages responsible energy and fuel consumption.

**SDG 13 – Climate Action**

Supports carbon emission awareness and environmentally responsible decisions.

## 🔮 Future Enhancements

- Machine Learning-based carbon emission forecasting.
- Integration with real-time electricity consumption data.
- Location-specific emission factors.
- Historical carbon footprint comparison.
- Advanced transportation emission analysis.
- User accounts and personalized dashboards.
- Improved OCR accuracy for different electricity bill formats.
- Interactive geographical emission visualization.
- Cloud-based database integration.
- Automated sustainability recommendations.

## ⚠️ Limitations

- Emission estimates depend on the configured emission factors.
- OCR accuracy depends on electricity bill image quality and formatting.
- Local image OCR requires Tesseract to be installed.
- The application does not independently verify uploaded activity data.
- Results are estimates and should not be treated as certified carbon accounting measurements.

## 📌 Project Information

| Attribute | Description |
|---|---|
| Project Name | Carbon Footprint Estimator |
| Domain | Environmental Sustainability |
| Subdomain | Data Analytics and Environmental Computing |
| Programming Language | Python |
| Framework | Flask |
| Data Processing | Pandas |
| OCR | Tesseract |
| Report Generation | ReportLab |
| Deployment Support | Vercel |

---
