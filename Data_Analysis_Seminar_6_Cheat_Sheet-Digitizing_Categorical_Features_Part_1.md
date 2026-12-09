<div style="text-align: center; font-family: 'Times New Roman', Times, serif; font-size: 16pt; font-weight: bold">

# Cheat Sheet for Data Analysis #6, Part 1<br>Digitizing Categorical Features
</div>

<div style="font-family: 'Times New Roman', Times, serif; font-size: 12pt; text-align: left">

Compare stones by weight, colour grade and certifying laboratory. The code blocks follow the five steps of the demo.

## 1. Load and check the diamonds

### Open Diamond.csv
```python
import pandas as pd
df = pd.read_csv("Diamond.csv")  # Keep the CSV in the same folder as the notebook.
```
*Meaning:* One row describes one diamond. The original columns stay available for checking.

### Check which names occur
```python
for column in ["colour", "certification"]:
    print(df[column].value_counts(dropna=False))  # Include missing labels.
df[["carat", "colour", "certification"]].isna().sum()
```
*Meaning:* Read the observed grades and labs before writing any codes. Check the source of an unfamiliar spelling or missing label.

---

## 2. Choose how to represent each column

### Separate measurements, ordered grades and names
```python
df[["carat", "colour", "certification"]].head(3)  # First three stones.
```
*Meaning:* Keep weight in carats. Give ordered colour grades a score. A laboratory name has no natural rank, so give each lab its own indicator.

---

## 3. Give colour grades a score

### Assign the scores in grade order
```python
grade_scale = {"I": 1, "H": 2, "G": 3, "F": 4, "E": 5, "D": 6}
colour_score = df["colour"].map(grade_scale).rename("colour_score")
colour_score.isna().sum()  # An unmapped grade gives a missing score.
```
*Meaning:* Higher scores mean a higher grade. In a distance calculation every adjacent grade now counts as one step. The grading order alone does not establish equal physical gaps.

---

## 4. Encode the certifying lab

### Give each lab its own column
```python
lab_flags = pd.get_dummies(
    df["certification"], prefix="lab", dtype=int, drop_first=False
)  # Name the indicators lab_..., display 0/1 and keep all labs.
```
*Meaning:* A 1 identifies the certifying lab. Each other column is 0. For two different labs exactly two flags change, whichever pair you compare.

### Read one example per lab
```python
lab_example = pd.concat([df["certification"], lab_flags], axis=1)
lab_example.drop_duplicates("certification").sort_values("certification")
```
*Meaning:* Place the original label beside the flags. Show each distinct lab once so all three patterns are visible.

---

## 5. Check the numerical table

### Assemble the five features
```python
features = pd.concat([df[["carat"]], colour_score, lab_flags], axis=1)
print(features.shape)  # Rows, then columns.
features.head(3)
```
*Meaning:* axis=1 places columns side by side and matches their row labels. The first stone should still correspond to row 0 of the original table.

### Verify the rows and both directions of the lab counts
```python
print(features.index.equals(df.index))       # Same rows and order?
print(features.isna().sum().sum())            # Any missing values?
print(lab_flags.sum(axis=1).eq(1).all())     # Exactly one lab per stone?
lab_flags.sum()                              # Number of stones per lab.
```
*Meaning:* Expect True, 0 and True. Compare the three lab totals with Step 1. The weight, grade and lab group can still contribute differently to distances.

---

**Remember.** A grade score encodes an order. One-hot columns encode membership. Decide what a one-unit difference should mean before using these features to compare rows.

[Diamond data dictionary](https://vincentarelbundock.github.io/Rdatasets/doc/Ecdat/Diamond.html) · [Series.map](https://pandas.pydata.org/docs/reference/api/pandas.Series.map.html) · [get_dummies](https://pandas.pydata.org/docs/reference/api/pandas.get_dummies.html).

</div>
