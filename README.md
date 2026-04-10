# FUTURE_ML_02 - Support Ticket Classification & Prioritization
Future Interns | Machine Learning Internship
Intern: Appau Gideon Kofi Amo

University: USTC | MSc Software Engineering (AI/ML)
Track: Machine Learning (ML)
CIN ID: SL24225010
Status: Completed

## Project Overview
This project builds an NLP-based machine learning system for customer support tickets.
Goal: Automatically classify tickets into categories and assign priority levels to reduce manual sorting and prioritize time-sensitive issues.

## Tools Used
- Python
- Pandas, NumPy
- NLTK
Scikit-learn
- TF-IDF Vectorizer
- Jupyter Notebook

## Project Steps
1. Load and explore the customer support ticket dataset
2. Clean and preprocess ticket text (lowercasing, stopword/punctuation removal)
3. Extract numerical features using TF-IDF vectorization.
4. Train 3 classification models (Multinomial NB, Logistic Regression, Random Forest)
5. Evaluate models using accuracy, precision, recall, and F1-score
6. Test models on real-world, ambiguous support tickets
7. Build a prediction function for end use.

## File Structure
- data/: Dataset (customer_support_tickets.csv)
- notebooks/: Jupyter code (main.ipynb)
- README.md: Project explanation
- requirements.txt: Libraries needed

## How to Run
1. Install libraries:
pip install -r requirements.txt
3. Open notebooks/main.ipynb
4. Run all cells (ensure NLTK stopwords are downloaded when prompted)
   
## Output Files
- classification_report_category.csv
- classification_report_priority.csv
- model_evaluation_report.txt
- sample_predictions.txt
  
## Business Value
This system helps:
- Reduce manual ticket sorting time for support teams
- Ensure urgent issues are routed and resolved faster
- Improve customer satisfaction by minimizing response delays
- Scale support operations efficiently as ticket volume grows