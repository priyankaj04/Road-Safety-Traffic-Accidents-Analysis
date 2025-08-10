# Analyzing Road Safety and Traffic Accidents 🚗
This project uses public safety data to identify factors contributing to road accidents. The insights can be genuinely impactful and provide excellent practice in handling time-series and categorical data.

`The Goal`: Identify high-risk conditions and times for road accidents. When do most accidents occur (hour of the day, day of the week)? What is the relationship between accident severity and factors like weather, lighting conditions, or speed limits?

`The Data`: Many governments provide public datasets. The "UK Road Safety Data" is a very comprehensive option available on Kaggle. You can also find data for other countries, including India, on government data portals.

## Analysis with Pandas, NumPy & Matplotlib:

`Pandas`: Work extensively with datetime columns to extract the hour, day of the week, and month. Use crosstab() or pivot_table() to create a matrix of accident counts by hour and day. Group data by Weather_Conditions or Light_Conditions and analyze the severity of accidents in each category.

`NumPy`: Create the data grid needed for a heatmap.

`Matplotlib`: The best visualization for this is a heatmap (plt.imshow()) showing accident frequency by the hour of the day and the day of the week.
Use stacked bar charts to show the proportion of slight, serious, and fatal accidents under different weather conditions.
Create pie charts to visualize the percentage of accidents by road type (e.g., single carriageway vs. motorway).


### Thankyou
