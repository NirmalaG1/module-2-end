Data Scientist (DS) 
Module - 2 
Module-End Assignment 
Assignment Task Overview 


Problem Statement 
In this project, you will analyze an online retail dataset containing customer transactions, product 
details, quantities, prices, and purchase dates. 
Businesses use such data to understand sales trends, customer behavior, and product performance. 
However, raw data requires cleaning, transformation, and analysis to generate meaningful insights. 
You will build a data analysis pipeline using NumPy, Pandas, Matplotlib, and Seaborn to clean data, 
perform analysis, visualize patterns, and derive actionable business insights. 


Objective 
● Clean and preprocess real-world data 
● Perform exploratory data analysis (EDA) 
● Create new features for analysis 
● Visualize trends using charts 
● Generate business insights 


Dataset: Online Retail Dataset – UCI Repository 


Assignment Tasks: 
Task 1 – Data Import & Setup 
● Load dataset using Pandas 
● Explore structure: head(), tail(), shape, columns 
● Convert InvoiceDate to datetime 


Task 2 – Data Cleaning 
● Handle missing values (remove null CustomerID) 
● Remove duplicates 
● Fix invalid values (negative quantity, invalid price) 


Task 3 – Feature Engineering 
● Create TotalPrice = Quantity × UnitPrice 
● Extract time features (Year, Month, Day, Hour) 
● Create categories (Customer Segment, Order Size, Day Type) 


Task 4 – Data Exploration 
● Use describe() and dataset overview 
● Analyze categories (value_counts(), unique()) 
● Perform groupby() (country, month, product) 


Task 5 – Data Wrangling 
● Aggregate data using groupby() 
● Sort to find the top customers and countries 
● Restructure data if needed 


Task 6 – Statistical Analysis 
● Analyze Quantity, UnitPrice, TotalPrice 
● Calculate mean, median, and mode 
● Find standard deviation, variance, and percentiles 


Task 7 – Data Visualization (Min 8 Plots) 


Matplotlib: 
● Line chart 
● Bar chart 
● Histogram 
● Box plot 
Seaborn: 
● Count plot 
● Violin plot 
● Heatmap 
● Pair plot 


Task 8 – Business Insights 
● Identify: 
○ Top country 
○ Best sales month 
○ Peak sales time 
● Analyze: 
○ Customer behavior 
○ High-value customers 
○ Top products 


Task 9 – GitHub Project Implementation 
● Create project folder structure: 
○ data/, notebooks/ or scripts/, README.md, requirements.txt 
● Use VS Code for development 
● Initialize Git: 
git init 
git add . 
git commit -m "Initial commit" 
● Push to GitHub: 
git remote add origin <repo_link> 
git push -u origin main 
Maintain version control with proper commits 




 
 

red in GitHub 
● Feedback: Provide a detailed scorecard with strengths and improvements 
