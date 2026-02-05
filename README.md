# Financial Dashboard - Power BI

A modern, light pink-themed financial analytics dashboard built with Power BI, featuring comprehensive sales and profit analysis with forecasting capabilities.

## 📊 Dashboard Overview

This Power BI dashboard provides interactive financial insights with a clean, professional light pink theme. It visualizes key business metrics and enables data-driven decision making through multiple interactive visualizations.

## 🎨 Theme

- **Color Scheme**: Light Pink / Rose Gold
- **Background**: Soft pink (#FFF5F7)
- **Accent Colors**: Various shades of pink (#FFB6C1, #FFC0CB, #FF69B4, #FF1493)
- **Design**: Modern, clean interface with semi-transparent visuals and drop shadows

## 📈 Key Features

### Visualizations

1. **Product Slicer** - Interactive filter for product selection
2. **Sales Trend Line Chart** - Time series analysis with 10-day forecasting
3. **Geographic Map** - Units sold distribution across countries
4. **Sales Donut Chart** - Sales breakdown by country
5. **KPI Cards**:
   - Sum of Gross Sales
   - Sum of Units Sold
   - Sum of Profit
   - Count of Products
6. **Multi-Row Card** - Latest financial data snapshot

### Analytics Features

- **Sales Forecasting**: 10-day forecast with 95% confidence intervals
- **Cross-visual Filtering**: Interactive drill-through capabilities
- **Real-time Metrics**: Automatic date filtering to current date
- **Dynamic Aggregations**: Sum, count, and other calculated measures

## 📁 Project Structure

```
Final Dashboard.pbix/
├── DataModel           # Data model and relationships
├── DiagramLayout       # Model diagram configuration
├── Metadata            # Dashboard metadata
├── Report/
│   ├── Layout          # Visual layouts and configurations
│   └── StaticResources/
│       └── SharedResources/
│           ├── BaseThemes/
│           │   └── CY25SU12.json    # Custom light pink theme
│           └── BuiltInThemes/
│               └── Bloom.json        # Base Bloom theme
├── SecurityBindings    # Security configuration
├── Settings            # Dashboard settings
├── Version             # Version information
└── [Content_Types].xml # Content type definitions
```

## 🗃️ Data Schema

The dashboard uses a `financials` table with the following fields:

- **Product** - Product names
- **Segment** - Business segment
- **Country** - Geographic location
- **Date** - Transaction date
- **Sales** - Sales amount
- **Gross Sales** - Gross sales amount
- **Units Sold** - Number of units
- **Profit** - Profit amount
- **COGS** - Cost of goods sold
- **Discounts** - Discount amounts
- **Discount Band** - Discount categories
- **Manufacturing Price** - Production cost
- **Sale Price** - Selling price
- **Month Number** - Month (numeric)
- **Month Name** - Month (text)
- **Year** - Year

## 🚀 Getting Started

### Prerequisites

- Microsoft Power BI Desktop (latest version)
- Windows OS

### Opening the Dashboard

1. Clone this repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/financial-dashboard-powerbi.git
   ```

2. Navigate to the folder
3. Note: This is an extracted .pbix structure. To view in Power BI Desktop, you'll need to package it back into a .pbix file or recreate the dashboard using these configurations.

### Customizing the Theme

The custom light pink theme is defined in:
- `Report/StaticResources/SharedResources/BaseThemes/CY25SU12.json`

To modify colors, edit the JSON file and update:
- `dataColors` - Chart and visual colors
- `background` - Background colors
- `foreground` - Text colors

## 🎨 Customization

### Changing Visual Colors

Visual-specific colors can be modified in the `Report/Layout` file. Look for color references like:
```json
"foreground":{"solid":{"color":{"expr":{"Literal":{"Value":"'#FFB6D9'"}}}}}
```

### Adjusting Transparency

Visual transparency is controlled by:
```json
"transparency":{"expr":{"Literal":{"Value":"72D"}}}
```
Values range from 0 (opaque) to 100 (fully transparent).

## 📊 Dashboard Metrics

- **Dimension**: 1280 x 720 pixels
- **Visuals**: 9 interactive components
- **Forecast Range**: 10 days ahead
- **Update Frequency**: Real-time (based on data refresh)

## 🔧 Technical Details

- **Version**: Power BI 5.69
- **Base Theme**: CY25SU12 (Custom)
- **Custom Theme**: Bloom (Modified)
- **Filter Experience**: Enhanced filter pane enabled
- **Responsive Design**: Enabled for all compatible visuals

## 📝 Features Highlights

✅ Custom light pink color theme  
✅ Sales forecasting with confidence intervals  
✅ Interactive cross-visual filtering  
✅ Semi-transparent backgrounds with drop shadows  
✅ Mobile-responsive design  
✅ Real-time date filtering  
✅ Geographic data visualization  
✅ KPI cards with large, bold fonts  

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

**Your Name**
- GitHub: [@YOUR_USERNAME](https://github.com/YOUR_USERNAME)

## 🙏 Acknowledgments

- Power BI for the excellent business intelligence platform
- Bloom theme as the base design inspiration

---

**Note**: This repository contains the extracted structure of a Power BI .pbix file. The actual .pbix file can be reconstructed from these components or you may want to include the packaged .pbix file for direct use.

Last Updated: February 2026
