# 🎯 C Programming Exam Task: Pointers & 2D Arrays

Welcome to my exam task repository! This project demonstrates the practical application of advanced C programming concepts, specifically focusing on **Pointers**, **User Defined Functions (UDF)**, and **2D Arrays** to solve algorithmic problems without relying on built-in library functions.

---

## 🚀 Problem Statements & Logic Breakdown

### 🔹 Q.1 Length Finder (`length_finder.c`)
**Objective:** Develop a program that finds the exact length of a given string using a pointer.
* **Logic Implemented:** Instead of relying on `strlen()`, this program initializes a character pointer to the base address of the string. A `while` loop traverses the memory addresses by incrementing the pointer until it encounters the null terminator (`\0`). The total number of increments gives the precise length of the string.

* Output Img
(https://drive.google.com/file/d/1pPSrk_4NxoqLIBuruut1XmYd59jEbNHC/view?usp=drive_link)

### 🔹 Q.2 Cubes Generator (`cubes_generator.c`)
**Objective:** Develop a program to find the cubes of all elements from a given 2D array using a Pointer and a UDF.
* **Logic Implemented:** Since 2D arrays are stored in contiguous memory locations, the program passes the base address of the 2D array to a UDF as an integer pointer. Using the pointer arithmetic formula `*(ptr + (i * cols) + j)`, we dynamically access each element, calculate its cube `(val * val * val)`, and display the result in a cleanly formatted matrix.

* Output Img
(https://drive.google.com/file/d/1ymlbwaO9USRcVzhryt5sRtxmplEMPazK/view?usp=sharing)

---

### Explaination Video
(https://drive.google.com/file/d/1CJNMjbicZEWCDaF947D1Txog_OC0IMPI/view?usp=sharing)

👨‍💻 Author
Aditya Yadav



