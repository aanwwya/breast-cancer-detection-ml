breast cancer detectiong using ml 


this my first time uploading a machine learning project to github, so this is a very basic beginner level ml project created mainly to understand the core concepts and workflow of machine learning.
this project uses python and machine learning to classify breast cancer tumors as malignant (cancerous) or benign (non-cancerous) using real medical data.

please note: this project is strictly for learning, practice, and documentation purposes!
it is not intended for real medical use or diagnosis <3 

what i was trying to learn:
-the goal of this project was to: learn how a basic ml project is structured
-work with a real healthcare dataset
-understand the full ML flow (data - model - prediction)
-practice uploading and documenting a project on GitHub for the first time

dataset information:
-dataset: breast cancer wisconsin dataset
-source: sklearn.datasets
-samples: 569
-features: 30 medical measurements

target output:
0 → Malignant (cancer)
1 → Benign (non-cancer)
each row represents one patient and each column represents tumor related medical features

tools & libraries used:
python
google colab
pandas – for data handling
numPy – for numerical operations
scikit-learn – for machine learning

project workflow:
this project follows a standard ml pipeline:
-import required libraries
-load the dataset
-separate features and target labels
-split data into training and testing sets
-train the ML model
-test the model
-make predictions on new data 

results: the model successfully predicts whether a tumor is benign or malignant. accuracy is only to understand model performance at a basic level

steps on how to run: open the notebook in google colab, run all cells step by step and view outputs and predictions 

what i learned:
-how machine learning works with real data
-how to train and test a simple ML model
-how ml can be applied in healthcare
-how to upload and document a project on github 

future improvements: 
-add more evaluation metrics 
-try other ml algorithms 
-improve prediction explanations 







