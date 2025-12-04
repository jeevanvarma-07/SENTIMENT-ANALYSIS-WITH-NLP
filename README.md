# SENTIMENT-ANALYSIS-WITH-NLP

*COMPANY*: CODTECH IT SOLUTIONS

*NAME*: JEEVAN VARMA

*INTERN ID*: CT04DR2749

*DOMAIN*: MACHINE LEARNING

*DURATION*: 4 WEEKS

*MENTOR*: NEELA SANTOSH

##Among the most often used uses of Natural Language Processing (NLP) and Machine Learning is sentiment analysis. Using a genuine Amazon consumer product review database, I completed a thorough end-to-end sentiment analysis assignment during this internship. The goal of the assignment was to use TF-IDF vectorization to extract significant features from textual reviews, develop a machine-learning model utilizing Logistic Regression, and determine whether each review had favorable or negative sentiment. This assignment shows my knowledge of text preparation, natural language processing pipelines, model creation, and evaluation indicators. 
 
 I started the project within a Jupyter Notebook environment, which offers an interactive platform for coding, testing, visualization, and explanation. Given its ease of use and the availability of sophisticated NLP and machine learning libraries, Python was the main programming language employed. Important Python modules used were pandas, NumPy, scikit-learn, matplotlib, and wordcloud. These libraries made it possible to vectorise text, build machine learning models, create graphics, and effectively manage the dataset. 
 
 The Datafiniti Amazon Consumer Reviews database—containing thousands of Amazon product evaluations together with characteristics like review text, rating, product name, and user information—was used in this job. Two main columns chosen for sentiment analysis were: 
 
 review reviews. text — containing the review messages 
 
 reviews; numerical ratings from 1 to 5 
 
 The raw text data was cleaned using a preprocessing pipeline. This entailed lowering the text, eliminating special characters, URLs, extraneous spaces, and filtering out empty or null reviews. The ratings were converted into binary sentiment labels: 1 and 2 were mapped to negative sentiment, 4 and 5 were mapped to positive sentiment. To minimize uncertainty, three-star ratings were handled as neutral and erased from the dataset. 
 
 TF-IDF Vectorization (Term Frequency–Inverse Document Frequency) was used in the next step to extract features from text into numerical representations. TF-IDF gives weights to words based on their relative occurrence in a document versus others. This approach enables the machine-learning model to recognize the relative value of every word or phrase. This project set TF-IDF to extract up to 30,000 features—including unigrams and bigrams—thereby giving a thorough portrayal of text.

 For modeling, Logistic Regression was chosen due to its effectiveness and popularity in text classification tasks. It is fast, interpretable, works well with high-dimensional data like TF-IDF, and delivers excellent accuracy for binary sentiment prediction. The model was trained on 80% of the dataset and tested on the remaining 20%.

Evaluation metrics used in this task included Accuracy, Precision, Recall, F1-Score, Confusion Matrix, and ROC Curve with AUC Score. These metrics showed that the model performed with high accuracy, successfully distinguishing between positive and negative sentiments. Visualizations such as the confusion matrix and ROC curve helped interpret model performance more clearly.

This sentiment analysis workflow is applicable in many real-world applications, including:

Product review analysis for e-commerce platforms

Social media monitoring

Customer feedback analysis

Brand reputation management

Chatbot sentiment understanding

Market research and trend analysis

Overall, this task allowed me to explore practical NLP concepts, build a complete machine-learning pipeline, apply real-world dataset processing, and generate meaningful insights using visualization and evaluation tools. It strengthened my understanding of Python, machine learning, and data analysis, making it highly valuable for future AI and data science projects.

#OUTPUT :
<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/c15d3bcb-d346-4dde-b8a3-b8367e32fdba" />

<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/700b236f-5249-4d95-b7c4-70380cf990aa" />
<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/a39eb148-3ef8-4fbd-8271-6d63e604c467" />

<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/f023ccdc-0ddd-40b9-8fd9-d6ef17275ef0" />
