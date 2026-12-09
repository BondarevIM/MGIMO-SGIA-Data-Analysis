<div style="text-align: center; font-family: 'Times New Roman', Times, serif; font-size: 16pt; font-weight: bold">

# Cheat Sheet for Data Analysis #6, Part 2<br>Principal Component Analysis (PCA)
</div>

<div style="font-family: 'Times New Roman', Times, serif; font-size: 12pt; text-align: left">

Use eight numerical indicators to draw a two-axis country map and to build a smaller table that retains a chosen share of the variation.

**What is variation?** It is the spread of values across rows. Life expectancies of 55, 70 and 85 years vary more than 69, 70 and 71, even though both sets average 70.

**Why use components?** Eight original columns are hard to plot together. A component gives one score per country by combining the measurements. The first two scores give coordinates for a flat plot. Their variance shares tell you how much of the spread is visible.

**Where does the file enter?** Step 1 reads it into `df` and selects `indicators`. Step 2 creates `scaled`. Step 3 fits `pca` and creates `scores`. Step 4 reads the fitted model's shares. Step 5 plots the scores. Rerun these steps after changing the file or the selected columns.

## 1. Load and check the countries

### Read the file and keep country names as row labels
```python
import pandas as pd
import matplotlib.pyplot as plt
from sklearn.preprocessing import StandardScaler
from sklearn.decomposition import PCA
df = pd.read_csv("Countries.csv")  # Keep the CSV beside the notebook.
indicators = df.set_index("Страны")  # The country name labels each row.
```
*Meaning:* Each row is one country. The remaining columns contain the eight indicators used in Seminar 7.

### Check names, types and missing values
```python
# Input: indicators from Step 1, built from df.
print(indicators.index.is_unique)  # Each country should occur once.
print(indicators.dtypes)
print(indicators.isna().sum())
print(indicators.nunique())         # Does each indicator vary?
```
*Meaning:* Use numerical columns with meaningful variation. Check the source of missing values before running PCA.

### Start from a different CSV

Keep the imports above. For a table of firms, use these lines in place of the two country setup lines. Then run the checks above and continue with Steps 2–5.

```python
df = pd.read_csv("Labour.csv")
indicators = df[["capital", "labour", "wage"]]  # Three measurements per firm.
# Your own CSV: replace the filename and the column names above.
# With a name column: indicators = df.set_index("name")[["height", "weight"]]
```
*Meaning:* Select the measurements you want to compare. Keep names and ID numbers as labels. For a two-axis plot, use at least two rows and two varying numerical columns.

---

## 2. Put the indicators on one scale

### Standardise the numerical columns
```python
# Input: indicators from Step 1. Output: scaled, with the same rows and columns.
scaler = StandardScaler()
scaled = pd.DataFrame(scaler.fit_transform(indicators),
                      index=indicators.index, columns=indicators.columns)
```
*Meaning:* For each indicator, subtract its mean and divide by its standard deviation. Zero is the column average. A value of +1 is one standard deviation above it.

---

## 3. Fit PCA and read the scores

### Calculate the components and keep the country names
```python
# Input: scaled from Step 2. pca stores the fit. scores holds the new coordinates.
pca = PCA(svd_solver="full")  # Use all available axes for the comparison.
values = pca.fit_transform(scaled)
scores = pd.DataFrame(values, index=scaled.index,
                      columns=[f"PC{i}" for i in range(1, values.shape[1] + 1)])
scores[["PC1", "PC2"]].head(3).round(2)  # First three countries.
```
*Meaning:* A score is a country's coordinate on a new axis. PC1 captures the largest spread. PC2 captures the largest remaining spread perpendicular to PC1.

### Read the first component's weights
```python
# Input: pca from Step 3 and the indicator names from scaled in Step 2.
pc1_weights = pd.Series(pca.components_[0], index=scaled.columns)
pc1_weights.loc[pc1_weights.abs().sort_values(ascending=False).index].round(2)
```
*Meaning:* Large absolute weights indicate which scaled indicators contribute most to PC1. Keep the signs when interpreting the direction.

**Who chooses the columns for each component?** You select the input measurements together in Step 1. PCA calculates a weight for each input on each axis from the scaled data. A weight near zero gives that input little influence on that axis.

**What else can the solver do?** `"full"` calculates all available axes directly, even when you ask for only two. `"auto"` chooses a method for you. `"randomized"` can estimate a few leading axes on large tables. `"covariance_eigh"` suits many rows and few columns. `"arpack"` calculates a limited number of axes.

### Set a fixed count if you already know it
```python
# Input: scaled from Step 2. This example keeps the full pca model for Step 4.
pca_two = PCA(n_components=2, svd_solver="full")
two_scores = pca_two.fit_transform(scaled)
print(two_scores.shape)  # Countries.csv gives (62, 2).
```
*Meaning:* `n_components=2` sets the count before fitting. With the default and the full solver, the count is the smaller of the number of rows and the number of inputs. Here that gives eight. For a percentage target, use the full fit and Step 4 instead.

---

## 4. Choose how many components to keep

### Compare individual and cumulative shares
```python
# Input: pca fitted to scaled in Step 3. scores.columns supplies only PC names.
shares = pd.Series(pca.explained_variance_ratio_, index=scores.columns)
cumulative = shares.cumsum()
pd.DataFrame({"Each (%)": 100 * shares,
              "Together (%)": 100 * cumulative}).round(1)
```
*Meaning:* Each is the share of total variation captured by a single axis. Together is the sum up to that row. Round only the displayed table.

### Select the first count that reaches a target
```python
# Input: cumulative from the full fit in Step 4 and scores from Step 3.
target = 0.90  # Target fraction greater than zero and at most 1.
n_keep = int((cumulative < target).sum()) + 1
n_keep = min(n_keep, len(cumulative))  # A 100% target keeps all available axes.
reduced = scores.iloc[:, :n_keep]  # All countries, first n_keep columns.
```
*Meaning:* Count the rows below the target, then include the next row. Use the full-precision fractions for this decision.

### See the choice on a graph
```python
# Input: cumulative and target from Step 4.
counts = range(1, len(cumulative) + 1)  # Component counts start at 1.
fig, ax = plt.subplots(figsize=(7, 4))
ax.plot(counts, 100 * cumulative, marker="o")
ax.axhline(100 * target, color="tab:orange", linestyle="--")
ax.set(xlabel="Components kept", ylabel="Share of total variation (%)")
plt.show()
```
*Meaning:* The first dot at or above the horizontal target identifies the smallest count that retains the required share.

---

## 5. Plot the countries and read the map

### Draw a country map with two axes
```python
# Input: PC coordinates from scores (Step 3) and shares from Step 4.
fig, ax = plt.subplots(figsize=(8, 6))  # Size in inches.
ax.scatter(scores["PC1"], scores["PC2"])
ax.set_xlabel(f"PC1 ({shares.iloc[0]:.1%} of variation)")
ax.set_ylabel(f"PC2 ({shares.iloc[1]:.1%} of variation)")
ax.set_aspect("equal", adjustable="datalim")  # Equal units on both axes.
plt.show()
```
*Meaning:* One dot is one country. Nearby dots have similar scores on the two displayed axes. Differences on the other components remain outside the plot.

---

**Remember.** Two axes give a picture. A variance target gives a component count for a smaller table. K-means in Seminar 7 chooses a group count separately and uses all eight scaled indicators.

[Countries data](https://github.com/artamonoff/ML-intro/blob/60ab7418e8d50ecead23b700636083bc5d7a05ea/datasets/Countries.csv) · [StandardScaler](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.StandardScaler.html) · [PCA](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.PCA.html).

</div>
