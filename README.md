# 🌱 Carbon Footprint Estimator

### Measure Your Impact. Understand Your Emissions. Build a Greener Future.

<p align="center">

**A Web-Based Carbon Emission Analysis and Estimation Platform**

</p>

## 🌐 Live Demo

**Try the application here:**

https://carbon-footprint-estimator-1ixk.vercel.app/

## 📌 Project Overview

Carbon Footprint Estimator is a web-based environmental analytics application developed using Python and Flask to estimate greenhouse gas emissions from everyday activities.

The application helps users understand their environmental impact by analyzing electricity consumption and transportation fuel usage.

Users can select the greenhouse gases they want to include in the calculation, enter electricity consumption details, provide petrol or diesel vehicle information, and obtain estimated emission results.

The platform also introduces CSV and electricity bill image-based input, helping simplify environmental data collection and analysis.

The main objective is to make carbon footprint estimation accessible, understandable, and useful for promoting sustainable living.

## 🎯 Project Objectives

- Estimate greenhouse gas emissions from electricity consumption.
- Calculate transportation-related emissions.
- Analyze petrol and diesel fuel usage.
- Support multiple greenhouse gas selections.
- Convert gas emissions into CO₂-equivalent values.
- Identify major sources of carbon emissions.
- Present emission results in an understandable format.
- Encourage environmentally sustainable practices.

## ✨ Key Features

### 1. Greenhouse Gas Selection
Users can select the gases they want to include in their calculations.

Supported gases:
- Carbon Dioxide (CO₂)
- Methane (CH₄)
- Nitrous Oxide (N₂O)
- Sulphur Dioxide (SO₂)

### 2. Electricity Consumption Analysis
- Accepts electricity consumption in kWh.
- Allows users to specify the consumption period.
- Supports days, months, and years as period units.
- Calculates electricity-related emissions.

### 3. Transportation Emission Calculator
- Supports petrol and diesel vehicle calculations.
- Accepts fuel consumption in litres.
- Collects vehicle manufacturing year.
- Uses the present year to estimate vehicle age.
- Includes an estimated vehicle-age adjustment in the calculation.

### 4. CSV and Electricity Bill Input
- Supports activity data submission through CSV files.
- Provides an electricity bill image input option on the homepage.
- Includes OCR-based electricity consumption extraction in the project implementation.

### 5. Multi-Gas Emission Analysis
- Supports multiple greenhouse gas categories.
- Uses emission factors for calculating gas emissions.
- Provides CO₂-equivalent emission estimation.

### 6. Environmental Recommendations
- Helps users understand their emission levels.
- Encourages efficient electricity consumption.
- Promotes responsible transportation choices.
- Supports awareness of sustainable practices.

### 7. Report Generation
- Supports downloadable carbon footprint analysis reports.
- Provides an organized presentation of calculated emissions.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web application framework |
| Pandas | Data processing |
| HTML | Frontend structure |
| CSS | Interface styling |
| JavaScript | Frontend functionality |
| Chart.js | Data visualization |
| Tesseract OCR | Text extraction from images |
| PyPDF | PDF text extraction |
| ReportLab | PDF report generation |
| JSON | Configuration and data storage |
| Vercel | Cloud deployment |

## ⚙️ Working Methodology

1. **Gas Selection:** Users select the greenhouse gases to include in the calculation.
2. **Activity Input:** Users enter electricity consumption or transportation details.
3. **Data Collection:** The application collects the required activity quantities and time periods.
4. **Data Processing:** Inputs are validated and processed.
5. **Emission Calculation:** Configured emission factors are applied to estimate emissions.
6. **CO₂ Equivalent Conversion:** Gas emissions are converted using their respective Global Warming Potential values.
7. **Result Generation:** The estimated carbon footprint is calculated and presented.
8. **Environmental Awareness:** Users can understand their emission contribution and explore ways to reduce it.

## 🧮 Mathematical Formulas

**1. Electricity Emissions**

\[
E = EC \times EF
\]

Where:
- E = Estimated emissions
- EC = Electricity consumption (kWh)
- EF = Electricity emission factor

**2. Transportation Emissions**

\[
E = FC \times EF
\]

Where:
- FC = Fuel consumption (litres)
- EF = Fuel emission factor

**3. Carbon Dioxide Equivalent**

\[
CO_2e = \sum_{i=1}^{n} E_i \times GWP_i
\]

Where:
- \(E_i\) = Emission of a particular gas
- \(GWP_i\) = Global Warming Potential of that gas

*Note: The actual emission estimates depend on the emission factors and calculation adjustments configured in the application.*

## 📂 Project Structure

```text
Carbon_Footprint_Estimator/
│
├── app.py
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
│
├── results/
│
├── vercel.json
│
├── README.md
└── Additional Documentation
```

## 🚀 Installation and Setup

### Prerequisites

- Python 3.12
- pip package manager
- Git
- Tesseract OCR (for local image-based OCR functionality)

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/Carbon-Footprint-Estimator.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Carbon-Footprint-Estimator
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

### Step 6: Configure Environment Variables

Create a `.env` file if optional external OCR services are required.

Example:

```env
OCR_SPACE_API_KEY=your_api_key
```

Do not upload your actual API key to GitHub.

### Step 7: Run the Application

```bash
python app.py
```

### Step 8: Open the Application

Visit:

```text
http://127.0.0.1:5000/
```

## 📖 How to Use the Application

1. Open the live application.
2. Select the greenhouse gases you want to calculate.
3. Proceed to the calculator.
4. Enter electricity consumption and select the appropriate time period.
5. Alternatively, enter petrol or diesel consumption and vehicle details.
6. Calculate the emissions.
7. Review the generated results.
8. Use the available reporting functionality to obtain the analysis report.

## 🌍 Applications

- Household carbon footprint estimation.
- Electricity consumption analysis.
- Transportation emission assessment.
- Environmental awareness programmes.
- Sustainable energy management.
- Educational institutions.
- Personal sustainability planning.

## 🌱 Sustainable Development Goals

**SDG 7 – Affordable and Clean Energy**

Encourages efficient electricity usage and awareness of energy consumption.

**SDG 11 – Sustainable Cities and Communities**

Promotes sustainable transportation and environmentally responsible communities.

**SDG 12 – Responsible Consumption and Production**

Encourages responsible energy and fuel consumption.

**SDG 13 – Climate Action**

Supports awareness of greenhouse gas emissions and climate change.

## 🔮 Future Enhancements

- Machine Learning-based carbon emission prediction.
- Real-time electricity consumption integration.
- Location-specific emission factors.
- Historical carbon footprint tracking.
- Advanced transportation emission analysis.
- Personalized carbon reduction recommendations.
- Interactive geographical emission visualization.
- User accounts and individual dashboards.
- Improved OCR support for different electricity bill formats.
- Integration with IoT-based energy monitoring systems.

## ⚠️ Limitations

- Results depend on the accuracy of user inputs and configured emission factors.
- OCR accuracy depends on the quality and format of uploaded bills.
- Emission estimates are approximate and are not certified carbon accounting measurements.
- The application does not independently verify all submitted activity data.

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
| Deployment | Vercel |
| Repository | GitHub |
