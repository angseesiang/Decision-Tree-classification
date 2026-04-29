# Decision Tree Classification

This project demonstrates a **Decision Tree Classification** model using Python and scikit-learn. The model predicts whether a user purchased a product after seeing a social network advertisement based on the user's **Age** and **Estimated Salary**.

The workflow includes data loading, train-test splitting, feature scaling, model training, prediction, evaluation, and decision boundary visualization.

## Technologies Used

- Python
- NumPy
- pandas
- Matplotlib
- scikit-learn
- DecisionTreeClassifier
- train_test_split
- StandardScaler
- confusion_matrix
- accuracy_score

## Project Files

```text
.
├── decision_tree_classification.ipynb
├── decision_tree_classification.py
├── Social_Network_Ads.csv
└── README.md
```

## Dataset

The project uses the `Social_Network_Ads.csv` dataset.

The dataset contains user information and whether the user purchased a product.

| Column | Description |
|---|---|
| `Age` | Age of the user |
| `EstimatedSalary` | Estimated salary of the user |
| `Purchased` | Target value: `0` = Not Purchased, `1` = Purchased |

## Project Workflow

1. Import required Python libraries.
2. Load the dataset using pandas.
3. Separate the independent variables and target variable.
4. Split the data into training and test sets.
5. Apply feature scaling using `StandardScaler`.
6. Train a `DecisionTreeClassifier` model.
7. Predict a new result.
8. Predict test set results.
9. Evaluate the model using a confusion matrix and accuracy score.
10. Visualize the decision boundaries for both training and test sets.

## Model Used

The project uses a **Decision Tree Classifier** from scikit-learn.

```python
from sklearn.tree import DecisionTreeClassifier

classifier = DecisionTreeClassifier(criterion='entropy', random_state=0)
classifier.fit(X_train, y_train)
```

The classifier is trained using the `entropy` criterion.

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/your-repository-name.git
cd your-repository-name
```

Install the required dependencies:

```bash
pip install numpy pandas matplotlib scikit-learn
```

## How to Run

### Run the Python Script

```bash
python decision_tree_classification.py
```

### Run the Jupyter Notebook

```bash
jupyter notebook decision_tree_classification.ipynb
```

## Important Note About File Path

The original Python file may contain an absolute local file path similar to:

```python
dataset = pd.read_csv(r'C:\Users\PC\Desktop\VScode\Social_Network_Ads.csv')
```

For GitHub or shared usage, it is better to use a relative path:

```python
dataset = pd.read_csv('Social_Network_Ads.csv')
```

Make sure `Social_Network_Ads.csv` is in the same folder as the Python script or notebook.

## Example Prediction

The project includes a sample prediction for a user with:

- Age: `30`
- Estimated Salary: `87000`

```python
classifier.predict(sc.transform([[30, 87000]]))
```

The model predicts whether this user is likely to purchase the product.

## Evaluation

The model is evaluated using:

```python
from sklearn.metrics import confusion_matrix, accuracy_score

cm = confusion_matrix(y_test, y_pred)
accuracy_score(y_test, y_pred)
```

The confusion matrix shows how many predictions were correct and incorrect, while the accuracy score gives the overall prediction accuracy.

## Visualization

The project visualizes the decision tree classification results using Matplotlib.

Two decision boundary plots are created:

1. Training set results
2. Test set results

These visualizations show how the Decision Tree model separates users into purchased and not-purchased classes.

## Learning Outcomes

By completing this project, you will understand how to:

- Load and prepare a classification dataset.
- Split data into training and test sets.
- Apply feature scaling with `StandardScaler`.
- Train a Decision Tree Classification model.
- Make predictions on new data.
- Evaluate classification performance.
- Visualize classification decision boundaries.

## Author

Created as a machine learning practice project using Python and scikit-learn.

## License

This project is open-source and available for learning and educational purposes.
