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

print(df1[['Fare', 'Distance', 'Tip', 'Total']].agg(['min', 'mean', 'max']))
        Fare  Distance    Tip   Total
min    5.000    0.4900  0.000   9.300
mean  10.625    2.2755  1.304  15.454
max   27.000    7.7000  6.150  36.950

print(df1['Payment'].fillna('Unknown').value_counts())
Payment
credit card    14
cash            6

print(df1['Pickup_borough'].value_counts())
Pickup_borough
Manhattan    19
Queens        1
Name: count, dtype: int64

### Visualizations using Matplotlib/Pandas Plot:  
#### Line Chart  
Plot a line chart to visualize the fare over time, using the pickup timestamp as the x-axis and 
fare as the y-axis. Ensure the pickup column is converted to a datetime format before plotting. 

#### Sort the Data Frame by the Pickup column
df1_sorted = df1.sort_values(by='Pickup')
#### Re-plot the line chart using the sorted data
plt.figure(figsize=(10,6))
plt.plot(df1_sorted['Pickup'], df1_sorted['Fare'], marker='*', color='green')
plt.xlabel('Pickup Timestamp')
plt.ylabel('Fare')
plt.xticks(rotation=45)
plt.title('Fare Over Time (Sorted Chronologically)')
plt.grid(True)
plt.tight_layout()
plt.show()

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/04292f79-077f-49cd-8c57-a2beb98cddf3" />



#### Bar Chart
#### Create a bar chart to show the total fare for each pickup_borough. Group the data by pickup_borough and sum the fare for each group.
#### Group the data by pickup_borough and sum the fare
borough_fares = df1.groupby('Pickup_borough')['Fare'].sum().reset_index()
#### Create the bar chart
plt.figure(figsize=(6, 5))
plt.bar(borough_fares['Pickup_borough'], borough_fares['Fare'], color=['skyblue', 'orange'])
plt.xlabel('Pickup Borough')
plt.ylabel('Total Fare ($)')
plt.title('Total Fare by Pickup Borough')
plt.grid(axis='y', linestyle='--', alpha=0.7)
plt.show()

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/d6bd8dd3-f1a8-4de5-86df-954d9aecabdf" />


#### Pie Chart  
Plot a pie chart showing the distribution of trips based on the payment method (credit card, cash, etc.). Each slice should represent the count of trips for a specific payment method. 

plt.figure(figsize=(5,5))
plt.pie(df1['Payment'].value_counts(), labels=df1['Payment'].value_counts().index, autopct='%1.1f%%', startangle=90)
plt.title('Distribution of Trips by Payment Method')
plt.axis('equal')
plt.show()

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/4ba33e83-85c1-4f22-be50-ebc7e67c59b7" />


#### Histogram  
Create a histogram to visualize the distribution of distance. Customize the number of bins for better granularity and ensure the plot is easy to interpret.

plt.figure(figsize=(8, 6))
plt.hist(df1['Distance'], bins=20, color='skyblue', edgecolor='black')
plt.xlabel('Distance (miles)')
plt.ylabel('Frequency')
plt.title('Distribution of Distance')
plt.grid(axis='y', linestyle='--', alpha=0.7)
plt.show()

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/75e266b1-727b-46d7-aba1-f7c6a0e6df0f" />


#### Box Plot  
Plot a box plot to visualize the distribution of tip amounts for each pickup_borough. Use pickup_borough as the categorical axis and tip as the numeric axis.

plt.figure(figsize=(8, 6))
sns.boxplot(x='Pickup_borough', y='Tip', data=df1, hue='Pickup_borough', palette='Set2', legend=False)
plt.xlabel('Pickup Borough')
plt.ylabel('Tip Amount ($)')
plt.title('Distribution of Tip Amounts by Pickup Borough')
plt.grid(axis='y', linestyle='--', alpha=0.7)
plt.tight_layout()
plt.show()

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/85511bcb-cb91-4913-a0af-79e76f6de90e" />



#### Visualizations using Seaborn:  
#### Count Plot  
Create a count plot to visualize the number of trips in each pickup_borough. The x-axis should represent the boroughs, and the y-axis should show the count of trips.

plt.figure(figsize=(8,6))
sns.countplot(x='Pickup_borough', data=df1, hue='Pickup_borough', palette='Set2', legend=False)
plt.xlabel('Pickup Borough')
plt.ylabel('Count of Trips')
plt.title("Number of Trips by Pickup Borough")
plt.xticks(rotation=45)
plt.show()

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/7032bc95-1e82-4dcd-98f7-7d072d798dee" />



#### Scatter Plot  
Plot a scatter plot to show the relationship between distance and fare. Use distance on the x-axis and fare on the y-axis to visualize any correlation. Color the points based on the pickup_borough to differentiate the trips by their respective boroughs.  

plt.figure(figsize=(10,6))
sns.scatterplot(x='Distance', y='Fare', data=df1, hue='Pickup_borough', palette='Set2')
plt.xlabel('Distance (miles)')
plt.ylabel('Fare ($)')
plt.title('Distance vs. Fare by Pickup Borough')
plt.grid(True)
plt.show()

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/5fbea0de-5cfd-4a9f-b994-84dcddc248f1" />



#### Heatmap  
Plot a heatmap to visualize the correlation between numerical variables such as distance, fare, tip, tolls, and total. Use a correlation matrix to highlight the relationships.  

plt.figure(figsize=(10, 6))
correlation_matrix = df1[['Distance', 'Fare', 'Tip', 'Tolls', 'Total']].corr()
sns.heatmap(correlation_matrix, annot=True, cmap='coolwarm', fmt=".2f", linewidths=0.5)
plt.title('Correlation Heatmap')
plt.show()

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/88cf1e14-c63e-45b9-85d8-78045ba698d0" />


#### Pair Plot  
Create a pair plot to visualize the pairwise relationships between distance, fare, tip, and total. Color the data points according to the pickup_zone column. to compare how different zones affect these variables.

plt.figure(figsize=(10, 6))
sns.pairplot(df1[['Distance', 'Fare', 'Tip', 'Total', 'Pickup_zone']], hue='Pickup_zone', palette='Set2')
plt.suptitle('Pair Plot of Distance, Fare, Tip, Total, and Pickup Zone', y=1.02)
plt.show()

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/22de1668-fa47-4e5d-a22b-5d6594d36029" />


#### Violin Plot  
Plot a violin plot to show the distribution of fare for each payment method. Use the payment method as the categorical axis and fare as the numeric axis to visualize its distribution.

plt.figure(figsize=(8, 6))
sns.violinplot(x='Payment', y='Fare', data=df1, hue='Payment', palette='Set2', legend=False)
plt.xlabel('Payment Method')
plt.ylabel('Fare ($)')
plt.title('Distribution of Fare by Payment Method')
plt.grid(axis='y', linestyle='--', alpha=0.7)
plt.show()

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/da277c64-a624-4573-949e-faf886ac3915" />

#### Conclusion:
  In this Assignment, I analyzed taxi trip data using Python, Pandas, Matplotlib, and Seaborn. I performed data cleaning, handled missing values, and explored patterns in fares, trip distances, and tips. I also created visualizations such as line charts and box plots to understand fare trends and tip distributions across pickup boroughs. This project helped me improve my data cleaning, analysis, and visualization skills.
Overall, this analysis provided useful insights into taxi trip patterns and helped me gain practical experience in data analysis.
