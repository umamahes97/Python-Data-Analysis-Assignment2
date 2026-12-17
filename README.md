## Data Analytics-Assignment2
## Assignment Title:
## Taxi Trip Data Analysis and Visualization
### Project Overview:
  This Assignment explores taxi trips using Python. The supplied Excel workbook, `taxis.xlsx`, contains **20 populated trip records** and **14 columns**. The analysis focuses on trip fares, distances, tips, payment methods, and pickup locations.

### Objectives:
- Inspect and clean the taxi trip data.
- Identify missing values and duplicate records.
- Analyze fares, distances, tips, and trip totals.
- Explore payment methods and pickup boroughs.
- Visualize trends and relationships using charts.
- Summarize findings and dataset limitations.

### Dataset Description:
- **Source file:** `taxis.xlsx`
- **Worksheet:** `taxis`
- **Rows records:** 20 
- **Columns:** 14
- **Trip dates:** March 2019

| Column | Description |
|---|---|
| Pickup | Pickup date and time |
| Dropoff | Dropoff date and time |
| Passengers | Recorded passenger count |
| Distance | Trip distance |
| Fare | Base trip fare |
| Tip | Tip amount |
| Tolls | Toll amount |
| Total | Recorded total amount |
| Color | Taxi color |
| Payment | Payment method |
| Pickup_zone | Pickup zone |
| Dropoff_zone | Dropoff zone |
| Pickup_borough | Pickup borough |
| Dropoff_borough | Dropoff borough |

### Tools and Libraries:
- **Python** for analysis
- **Pandas** for data loading and cleaning
- **NumPy** for numerical operations (optional)
- **Matplotlib / Seaborn** for visualization
- **Google Colab / Jupyter Notebook** for running the code
- **Excel** as the dataset format

### Loading the Taxis Dataset 
df = sns.load_dataset("taxis")
df1 = pd.read_excel("taxis.xlsx")
<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/6eece846-8535-4723-9974-ae0cce680dca" />

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/b5b86bb0-145a-4e93-822c-73ac3413e036" />

### Handling Missing Values: 
● Check for missing values in the dataset and identify columns with missing data. 
● Impute missing values using appropriate strategies based on the column type (e.g., using the mean, median, or mode for numerical columns and the mode for categorical columns).
<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/0a5b15f8-0e97-40b4-8f3a-14b7e64e6976" />

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/3ddf4cb2-7597-4372-8aec-fd3d29ea6b51" />

<img width="940" height="619" alt="image" src="https://github.com/user-attachments/assets/d2cbe4a5-c0cb-4567-83e7-164fc27c68d9" />





 






