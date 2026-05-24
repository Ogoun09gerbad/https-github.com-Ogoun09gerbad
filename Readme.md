
[![freeCodeCamp](https://img.shields.io/badge/freeCodeCamp-Project-blue)](https://www.freecodecamp.org/)

# Mean-Variance-Standard Deviation Calculator

🚀 freeCodeCamp Certification Project  
🔗 https://www.freecodecamp.org/

This project is part of the **freeCodeCamp Data Analysis with Python Certification**.

It implements a function that computes statistical calculations (mean, variance, standard deviation, min, max, and sum) on a 3x3 matrix using NumPy.

---

## 📌 Project Description

The function `calculate()` takes a list of 9 numbers, converts it into a 3x3 NumPy array, and returns a dictionary containing statistical calculations along both axes (rows and columns) as well as the flattened matrix.

---

## ⚙️ Features

For a given 3x3 matrix, the function computes:

- Mean
- Variance
- Standard Deviation
- Maximum value
- Minimum value
- Sum

Each metric is calculated for:
- Columns (axis = 0)
- Rows (axis = 1)
- Flattened matrix

---

## 🧮 Example

```python
calculate([0,1,2,3,4,5,6,7,8])
````

### Output:

```python
{
  'mean': [[3.0, 4.0, 5.0], [1.0, 4.0, 7.0], 4.0],
  'variance': [[6.0, 6.0, 6.0], [0.6666666666666666, 0.6666666666666666, 0.6666666666666666], 6.666666666666667],
  'standard deviation': [[2.449489742783178, 2.449489742783178, 2.449489742783178], [0.816496580927726, 0.816496580927726, 0.816496580927726], 2.581988897471611],
  'max': [[6, 7, 8], [2, 5, 8], 8],
  'min': [[0, 1, 2], [0, 3, 6], 0],
  'sum': [[9, 12, 15], [3, 12, 21], 36]
}
```

---

## 🚀 How to Run

1. Install dependencies:

```bash
pip install numpy
```

2. Run the program:

```bash
python main.py
```

---

## 📁 Project Structure

```
mean-var-std/
│── mean_var_std.py
│── main.py
│── test_module.py
│── README.md
```

---

## 🛠️ Technologies Used

* Python 3
* NumPy

---

## 📚 Author

Created as part of the freeCodeCamp Data Analysis with Python certification.

```
