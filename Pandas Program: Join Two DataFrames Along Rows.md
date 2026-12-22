# 🧪 Pandas Program: Join Two DataFrames Along Rows

## 🎯 AIM

To write a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame.

---

## 🧠 ALGORITHM

1. **Import Libraries**: Import the `pandas` library.
2. **Create First DataFrame**: Use a dictionary to create `student_data1`.
3. **Create Second DataFrame**: Use another dictionary to create `student_data2`.
4. **Concatenate DataFrames**: Use `pd.concat()` with `axis=0` to concatenate both DataFrames row-wise.
5. **Display Result**: Print the new combined DataFrame.

---

## 💻 Program
```python
import pandas as pd

student_data1 = {
    'student_id': ['S1', 'S2', 'S3', 'S4'],
    'name': ['Dinesh', 'Ramesh', 'Kumar', 'Arun'],
    'marks': [200, 210, 190, 222]
}

student_data2 = {
    'student_id': ['S5', 'S6', 'S7', 'S8'],
    'name': ['Suresh', 'Raj', 'Vijay', 'Mani'],
    'marks': [220, 201, 230, 215]
}

df1 = pd.DataFrame(student_data1)
df2 = pd.DataFrame(student_data2)

df3 = pd.concat([df1, df2], axis=0)

print(df3)
```


## Output
```
  student_id    name  marks
0         S1  Dinesh    200
1         S2  Ramesh    210
2         S3   Kumar    190
3         S4    Arun    222
0         S5  Suresh    220
1         S6     Raj    201
2         S7   Vijay    230
3         S8    Mani    215
```

## Result
Thus, the Pandas program was successfully executed to join two DataFrames row-wise using pd.concat() with axis=0.

