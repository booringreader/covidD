# COVID-19 Data Analysis Dashboard 🦠

An interactive web dashboard built with Streamlit that provides real-time COVID-19 data analysis from the disease.sh API (Johns Hopkins CSSE data source). Features beautiful visualizations, data filtering, and export capabilities.

## Features

### 📊 Interactive Dashboard
- **Real-Time Data**: Fetches up to 365 days of historical COVID-19 data
- **Country Selection**: Choose from 15 countries to analyze
- **Interactive Charts**: 
  - Time-series line charts with Plotly
  - Bar charts for country comparisons
  - Pie charts for death distribution
  - Death rate comparison charts
- **KPI Metrics**: Global statistics at a glance
- **Data Tables**: Formatted tables with sorting and filtering
- **Export Options**: Download data as CSV or Excel

### 🎨 User Interface
- Clean, modern design with Streamlit
- Sidebar controls for easy filtering
- Tabbed interface for different views:
  - Visualizations tab
  - Data tables tab
  - Export tab
- Responsive layout that works in the browser

## Quick Start

The dashboard runs automatically when you start the project. Simply:

1. Click the **Run** button
2. Wait for the app to load (about 5-10 seconds)
3. View the dashboard in the preview pane

## Usage

### Sidebar Controls
- **Select Countries**: Choose which countries to analyze (default: top 10)
- **Days of Historical Data**: Adjust from 30 to 365 days
- **Refresh Data**: Click to reload fresh data from the API

### Main Dashboard
- **Global Statistics**: View total cases, deaths, death rate, and country count
- **Visualizations**: Interactive charts showing trends and comparisons
- **Data Tables**: Detailed data with regional summaries and timelines
- **Export**: Download your data in CSV or Excel format

## Available Countries

USA, India, Brazil, UK, France, Germany, Italy, Spain, Canada, Australia, Mexico, Russia, Japan, South Korea, Indonesia

## Data Source

This project uses the [disease.sh API](https://disease.sh/), which aggregates data from Johns Hopkins CSSE.

**Note**: Recent data may not include recovery figures as the API no longer tracks recoveries for most regions.

## Technical Details

### Project Structure
```
.
├── app.py              # Streamlit dashboard application
├── data_service.py     # Data fetching and processing logic
├── main.py             # Legacy console script (optional)
├── pyproject.toml      # Project dependencies
├── outputs/            # Generated Excel reports
└── README.md           # This file
```

### Dependencies
- **streamlit**: Web dashboard framework
- **plotly**: Interactive visualizations
- **pandas**: Data manipulation
- **requests**: API calls
- **openpyxl**: Excel export

All dependencies are automatically installed via `pyproject.toml`.

### Command-Line Usage

If you want to run the console version instead:
```bash
python main.py
```

This will generate PNG charts and an Excel file instead of running the web interface.

## Features in Detail

### 📈 Visualizations Tab
- **Cases Trend Over Time**: Line chart showing the progression of cases for all selected countries
- **Total Cases by Country**: Bar chart ranking countries by total cases
- **Deaths by Country**: Pie chart showing distribution of deaths
- **Death Rate by Country**: Bar chart comparing death rates as percentages

### 📋 Data Tables Tab
- **Regional Summary**: Complete statistics with formatted numbers
- **Detailed Timeline**: Select a country to view day-by-day data

### 📥 Export Tab
- **Download Regional Summary**: CSV format
- **Download Full Dataset**: CSV format
- **Generate Excel Report**: Multi-sheet workbook with all data

## Error Handling

The dashboard includes robust error handling:
- API request failures are caught and displayed
- Missing data is handled gracefully
- Date parsing errors are automatically corrected
- Recovery data defaults to 0 when unavailable

## Performance

- Data is cached for 1 hour to reduce API calls
- Supports analysis of up to 5,475 data points (15 countries × 365 days)
- Dashboard loads in 5-10 seconds depending on data range

## Notes

- The dashboard automatically refreshes when you change filters
- Data is updated hourly from the source API
- Recovery statistics may show 0 for recent data (API limitation)
- Browser console warnings about WebSocket are normal and can be ignored
