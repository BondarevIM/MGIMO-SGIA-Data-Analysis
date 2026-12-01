<div style="text-align: center; font-family: 'Times New Roman', Times, serif; font-size: 16pt; font-weight: bold">

# Cheat Sheet for Data Analysis #7<br>Clustering
</div>

<div style="font-family: 'Times New Roman', Times, serif; font-size: 12pt; text-align: left">

K-means helps us find countries with similar profiles. We choose how many groups to make (k). Each country goes to the group with the nearest centre. The centre is the group's average profile across the eight indicators, all on the same scale.

Other clustering methods include DBSCAN, HDBSCAN, spectral clustering and BIRCH.

## 1. Import libraries and load the data

### 1.1 Import the tools
```python
# 1.1 Import the tools used in this notebook.
import pandas as pd                  # Read and inspect the country table.
import matplotlib.pyplot as plt      # Draw the elbow and country charts.
import seaborn as sns                # Colour and mark the country groups.
from sklearn.preprocessing import StandardScaler  # Put units on a common scale.
from sklearn.cluster import KMeans                # Group similar countries.
from sklearn.metrics import silhouette_score      # Compare how groups separate.
```
*Meaning:* `pandas` holds the table, `matplotlib` and `seaborn` draw charts, and scikit-learn scales the indicators, fits k-means and calculates the silhouette

### 1.2 Load the CSV file
```python
# 1.2 Open the CSV from the same folder as this notebook.
df = pd.read_csv("Countries.csv")
```
*Meaning:* Reads the [CSV file](https://github.com/artamonoff/ML-intro/blob/60ab7418e8d50ecead23b700636083bc5d7a05ea/datasets/Countries.csv) into `df`. Keep the file in the same folder as the notebook

---

## 2. Check the data

### Check shape, types and missing values
```python
# 2 Check how many rows and columns the file contains.
print(df.shape)
print(df.dtypes)          # Check which columns contain numbers.
print(df.isna().sum())    # Count missing values in each column.
df.head(3)                # Display the first three countries.
```
*Meaning:* Check that one row represents one observation and the selected columns contain usable values

---

## 3. Prepare the indicators

### Put numerical columns on a common scale
```python
# 3 Keep country names in df for the results table.
features = df.drop(columns=["Страны"])  # Use only the numerical indicators.
# Put each indicator on a common scale before measuring distance.
X_scaled = StandardScaler().fit_transform(features)
print(X_scaled.shape)     # Rows are countries, columns are indicators.
```
*Meaning:* [StandardScaler](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.StandardScaler.html) centres each numerical column at zero and divides it by its standard deviation. Keep the original table for display

---

## 4. Choose the number of clusters

### 4.1 Try a range of group counts
```python
# 4.1 Fit trial models on the same eight scaled indicators.
rows = []
for k in range(1, 9):          # Try 1 through 8. Python stops before 9.
    trial = KMeans(
        n_clusters=k,          # Number of groups in this trial.
        init="random",         # Pick starting centres at random.
        n_init=10,             # Try ten starts and keep the tightest fit.
        random_state=0,        # Repeat the same starts on the next run.
    )
    trial.fit(X_scaled)
    counts = pd.Series(trial.labels_).value_counts()
    score = None               # One group has no other group to compare.
    if k >= 2:
        score = silhouette_score(X_scaled, trial.labels_)
    rows.append({"k": k, "Inertia": trial.inertia_,
                 "Silhouette": score, "Smallest group": counts.min()})
comparison = pd.DataFrame(rows)
```
*Meaning:* Each row in `comparison` records one trial with [KMeans](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.KMeans.html). Compare inertia, silhouette and the size of the smallest group. One group supplies the starting point for inertia

### 4.2 Read the elbow plot
```python
# 4.2 Draw the elbow plot. Each dot is one trial model.
plt.plot(comparison["k"], comparison["Inertia"],
         marker="o")          # Mark each tested number of groups.
plt.xticks(comparison["k"])   # Show every tested k on the horizontal axis.
plt.ylim(bottom=0)            # Start the spread scale at zero.
plt.xlabel("Number of groups (k)")
plt.ylabel("Inertia (within-group spread)")
plt.title("Where does the drop in spread slow down?")
plt.tight_layout()            # Keep axis labels inside the figure.
plt.show()
```
*Meaning:* On the [elbow plot](https://ubc-cs.github.io/cpsc330-book/book/14_K-Means.html#the-elbow-method), look for the bend after which extra groups reduce the spread more slowly. A gradual bend can support more than one choice

### 4.3 Compare the silhouette scores
```python
# 4.3 Keep choices with at least two groups and compare their results.
choices = comparison[comparison["k"] >= 2]
choices.round(3)              # Round the displayed values only.
```
*Meaning:* A higher average [silhouette](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.silhouette_score.html) means better separation on the same features. Check how many observations are in the smallest group

### 4.4 Record your choice
```python
# 4.4 Enter your choice after reading the elbow and silhouette.
chosen_k = 7                  # The worked example uses 7. You may choose 2 to 8.
```
*Meaning:* Write one sentence using the bend in the plot and a value from the table

---

## 5. Fit the model

### 5.1 Assign a group to each observation
```python
# 5.1 Fit the final model with the k chosen in Step 4.
model = KMeans(
    n_clusters=chosen_k,       # Use your chosen number of groups.
    init="random",             # Pick starting centres as in the trials.
    n_init=10,                 # Try the same ten starts.
    random_state=0,            # Repeat the same sequence of starts.
)
labels = model.fit_predict(X_scaled)  # Get one group number per country.
```
*Meaning:* Use the same scaled columns and settings as in the trials so the chosen row can be reproduced

### 5.2 Display rows with the Cluster column
```python
# 5.2 Add the final labels to a copy of the original table.
# The model kept df's row order. Attach the labels before sorting the rows.
df_clusters = df.copy()
df_clusters["Cluster"] = labels.astype(str)  # Treat numbers as group names.
names = ["Норвегия", "Чили", "Аргентина"]    # Show three familiar countries.
cols = ["Страны", "ИРЧП", "ВВП д/н", "Cluster"]
df_clusters.loc[df_clusters["Страны"].isin(names), cols]
```
*Meaning:* The labels follow the model input row by row. Add them to the original table before sorting it or selecting rows for the preview

### 5.3 Check group sizes
```python
# 5.3 Count every country, including those outside the preview.
sizes = df_clusters["Cluster"].value_counts().sort_index()
print(sizes)
print("Total:", sizes.sum())
```
*Meaning:* All group sizes together should equal the number of observations

---

## 6. Plot and explain the result

### 6.1 Draw the two country charts
```python
# 6.1 Draw the same countries before and after colouring.
fig, axes = plt.subplots(1, 2, figsize=(11, 4), sharex=True, sharey=True)
# One row, two panels, 11 by 4 inches. Both panels share the same scales.
x = "ИРЧП"                    # Horizontal axis uses the original HDI.
y = "ВВП д/н"                 # Vertical axis uses original GDP per capita.
sns.scatterplot(data=df_clusters, x=x, y=y, ax=axes[0])
order = sorted(df_clusters["Cluster"].unique())  # Order the legend by label.
sns.scatterplot(data=df_clusters, x=x, y=y, ax=axes[1],
                hue="Cluster", style="Cluster",  # Give each group a colour and shape.
                hue_order=order, style_order=order,   # Same label order for both.
                palette="colorblind")                # Distinct group colours.
axes[0].set_title("Before colouring")
axes[1].set_title(f"After colouring: {chosen_k} groups")
for ax in axes:
    ax.set_xlabel("Human Development Index (HDI)")
axes[0].set_ylabel("GDP per capita (dataset units)")
plt.tight_layout()            # Leave room for labels on both panels.
plt.show()
```
*Meaning:* The axes show two original indicators. In the [scatter plot](https://seaborn.pydata.org/generated/seaborn.scatterplot.html), colours and shapes show the groups formed using all selected indicators

### 6.2 Read the group profile
```python
# 6.2 Describe a group using original units.
groups = df_clusters.groupby("Cluster")    # One row in the summary per group.
profile = groups[["ИРЧП", "Безработица (%)"]].median()
profile["Countries"] = groups.size()
profile.round(3)              # Display medians to at most three decimals.
```
*Meaning:* For each group, read its size and its medians. A median is the middle value after sorting, or the average of the middle two

---

## Practical Tips

1. **Run the cells in order.** Keep the CSV beside the notebook.
2. **Use the same scaled table** for every trial and the final fit. Use the original units for the charts and medians.
3. **Attach the labels before sorting.** After the labels are in the table, each label stays with its row.
4. **To test another final choice**, change `chosen_k` in 4.4 and rerun Steps 5 and 6.

Remember: the elbow plot and the silhouette table help you choose the number of groups. The labels from the final fit connect your table, charts and group summary.

</div>
