# 🚴 Cyclistic Bike-Share Analysis

## 📊 Google Data Analytics Capstone Project

![Project Status](https://img.shields.io/badge/Status-In%20Progress-yellow)
![Python](https://img.shields.io/badge/Python-3.8+-blue)
![License](https://img.shields.io/badge/License-MIT-green)

## 📋 Project Overview

This project analyzes historical bike trip data from **Divvy** (Chicago's bike-share program) to understand how casual riders and annual members use the service differently. The goal is to provide data-driven insights that will help convert casual riders into annual members.

**Case Study Context**: Cyclistic (fictional company based on real Divvy data) wants to maximize annual memberships to ensure future growth.

## 🎯 Business Task

Analyze Divvy bike-share data to:
1. Understand usage differences between casual riders and annual members
2. Identify why casual riders would buy annual memberships  
3. Recommend digital marketing strategies to convert casual riders

## 📁 Repository Structure

```
cyclistic-bike-share-analysis/
├── data/
│   ├── raw/              # Original CSV files (not tracked)
│   └── processed/        # Cleaned datasets
├── notebooks/            # Jupyter notebooks for analysis
│   ├── 01_data_cleaning.ipynb
│   ├── 02_exploratory_analysis.ipynb
│   └── 03_visualizations.ipynb
├── src/                  # Python scripts
│   ├── data_processing.py
│   └── visualization.py
├── visualizations/       # Charts and graphs
├── reports/              # Final analysis report
├── README.md
├── requirements.txt
└── .gitignore
```

## 📊 Dataset

**Source**: [Divvy Bikes System Data](https://divvy-tripdata.s3.amazonaws.com/index.html)  
**License**: Data made available by Motivate International Inc. under this [license](https://divvybikes.com/data-license-agreement)

**Time Period**: 12 months (January 2024 - December 2024)

**Data Fields**:
- ride_id
- rideable_type (classic, electric, docked)
- started_at, ended_at
- start_station_name, start_station_id
- end_station_name, end_station_id  
- start_lat, start_lng, end_lat, end_lng
- member_casual (membership type)

## 🔍 Analysis Questions

1. How do annual members and casual riders differ in:
   - Trip duration?
   - Time of day usage?
   - Day of week patterns?
   - Seasonal trends?
   - Bike type preferences?
   - Popular routes/stations?

2. What insights can inform marketing strategy?

## 🛠️ Technologies Used

- **Python 3.8+**
- **Pandas** - Data manipulation and cleaning
- **NumPy** - Numerical computations
- **Matplotlib & Seaborn** - Data visualization
- **Jupyter Notebook** - Interactive analysis
- **Git & GitHub** - Version control

## 📈 Key Findings

*Coming soon - Analysis in progress*

## 💡 Recommendations

*Coming soon - Based on analysis results*

## 🚀 Getting Started

### Prerequisites

```bash
python >= 3.8
pip
```

### Installation

1. Clone the repository:
```bash
git clone https://github.com/majjitharun525/cyclistic-bike-share-analysis.git
cd cyclistic-bike-share-analysis
```

2. Create virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Download data:
- Visit [Divvy Data](https://divvy-tripdata.s3.amazonaws.com/index.html)
- Download monthly ZIP files for your analysis period
- Extract to `data/raw/` directory

## 📊 Visualizations

*Sample visualizations will be added here*

## 👨‍💻 Author

**Majji Tharun**
- GitHub: [@majjitharun525](https://github.com/majjitharun525)
- LinkedIn: [Connect with me](https://linkedin.com/in/your-profile)
- Project: Google Data Analytics Professional Certificate Capstone

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [Google Data Analytics Professional Certificate](https://www.coursera.org/professional-certificates/google-data-analytics)
- [Divvy Bikes](https://divvybikes.com/) for providing the dataset
- Motivate International Inc. for data access

## 📝 Project Status

- [x] Repository setup
- [ ] Data collection and cleaning
- [ ] Exploratory data analysis
- [ ] Data visualization
- [ ] Statistical analysis
- [ ] Final report and recommendations
- [ ] Presentation creation

---

**Last Updated**: December 2025
