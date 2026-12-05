# EIGENVALUES-AND-EIGENVECTORS
## Aim:
To write a python program to find the Eigenvalues and Eigen Vectors
## Equipment’s required:
1. 	Hardware – PCs
2. 	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## ALGORITHM:

Step1 : Import numpy to perform matrix operations.

Step 2: Create a matrix using numpy.array()

Step 3: Using the np.linalg.eig(), we get two results (first is eigenvalue and second is eigenvector) of the given matrix.

Step 4: Print the eigenvalues and eigenvectors


## Program:
```
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
a=np.array([[4,2],[2,4]])
values,vectors=np.linalg.eig(a)
print("Eigen values are",values,"and Eigen Vectors are",vectors)
```

## Output:

<img width="1209" height="832" alt="image" src="https://github.com/user-attachments/assets/b3be3115-c765-405d-8930-273cdcbf7f92" />

## Result:
Thus the Eigenvalue and Eigenvector is successfully solved using python program
