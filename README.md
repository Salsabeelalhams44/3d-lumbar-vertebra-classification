# 3D Lumbar Vertebra Classification

This is a group project for the AI & ML for Data Science course at the University of Glasgow. We used Python to predict which level of the lower spine a vertebra came from (L1 to L5) based on its 3D shape.

## What we did

We worked with 150 3D shapes from 30 people. We kept all shapes from the same person together when splitting the data so no person appeared in both training and testing. We used principal component analysis (PCA) to represent each shape with fewer numbers. We compared k-nearest neighbours, a linear support vector machine (SVM) and logistic regression.

## Results

On our test split, the linear SVM with 30 PCA components correctly classified 42 of 45 shapes (93.3%). Without PCA, it correctly classified 40 of 45 (88.9%). That's two more correct predictions on this split; we would need more tests to see if the improvement holds.

## Tools

Python, Jupyter Notebook, NumPy, scikit-learn, Matplotlib and PyVista.

## My contribution

I completed the accuracy trend analysis and the model benchmarking.
