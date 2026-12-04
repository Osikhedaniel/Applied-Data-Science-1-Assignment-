Superstore Sales Analysis and K-Means Clustering

Project Overview

This project explores the Sample Superstore dataset to better understand sales and profit performance and identify patterns in customer orders. Using Python, I carried out exploratory data analysis, examined relationships between key variables, and applied K-Means clustering to group orders based on their sales and profit values.

The project also looks at how profit varies across different product categories and regions, using visualisations to make the results easier to understand.

Dataset

The project uses the Sample Superstore dataset, which contains 9,994 order records and 21 columns.

Some of the key columns used in the analysis include:

- Sales: Revenue generated from each order.
- Quantity: Number of products purchased.
- Discount: Discount applied to an order.
- Profit: Profit or loss generated from an order.
- Category: Product category.
- Region: Geographical region where the order was placed.

 Tools and Libraries

The analysis was carried out using Python and the following libraries:

- Pandas – Data loading and manipulation.
- NumPy – Numerical operations.
- Matplotlib – Data visualisation.
- Seaborn – Statistical visualisation and correlation heatmap.
- Scikit-learn – K-Means clustering, silhouette scoring and data scaling.

 Project Workflow

 1. Exploring Relationships Between Variables

I used a Pearson correlation heatmap to examine the relationships between Sales, Quantity, Discount and Profit.

This helped identify how strongly these variables are related and whether their relationships are positive or negative.

 2. Preparing the Data

For the clustering analysis, I selected the Sales and Profit columns and used MinMaxScaler to scale the values.

Scaling was important because Sales and Profit have different ranges, and I wanted both variables to contribute fairly to the clustering process.

 3. Finding the Appropriate Number of Clusters

I used two methods to determine the number of clusters for the K-Means algorithm:

- Silhouette Score: Used to assess how well the data points fit within their assigned clusters and how separated the clusters are.
- Elbow Method: Used to examine how the Within-Cluster Sum of Squares (WCSS) changes as the number of clusters increases.

I tested cluster values between 2 and 10. Based on the silhouette scores, 2 clusters produced the highest score of 0.92.

 4. Applying K-Means Clustering

After selecting the number of clusters, I fitted the K-Means algorithm to the scaled Sales and Profit data.

The results were then inverse-transformed to their original scale and displayed in a scatter plot. This made it easier to understand how orders were grouped according to their sales and profit values.

 5. Comparing Profit Across Regions and Product Categories

I also used a grouped bar chart to compare total profit across Furniture, Office Supplies and Technology in the four regions.

This helped highlight differences in regional performance and identify product categories that contributed more or less to overall profit.

 Key Findings

- Sales had a moderate positive correlation with Profit (0.48).
- Discount had a weak negative correlation with Profit (-0.22).
- K-Means clustering identified two clusters as the best option based on the silhouette score of 0.92.
- The clustering visualisation showed a clear separation between orders with generally lower and higher sales and profit values.
- Profit performance varied across product categories and regions, with Office Supplies and Technology performing better than Furniture in most regions.
- The Central region recorded a loss in Furniture.

Conclusion

This project gave me an opportunity to work with a real-world sales dataset, explore relationships between business variables and apply K-Means clustering to identify patterns in order data.

It also helped me gain practical experience with data scaling, silhouette scores, the Elbow Method and data visualisation using Python.
