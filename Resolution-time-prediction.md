ServiceNow Ticket Resolution Time Prediction

Business Problem: ServiceNow Ticket Resolution Time Prediction is an essential aspect of IT service management, as it provides a way to estimate the time required to resolve a service ticket. The prediction helps to optimize the workflow by providing insights into ticket resolution time, which helps in efficient allocation of resources, reducing wait time, and improving customer satisfaction. Overall, ServiceNow Ticket Resolution Time Prediction helps IT teams to work more efficiently and effectively, reducing downtime, improving customer satisfaction, and delivering better outcomes.

Objective: Building a machine learning model to predict ServiceNow ticket resolution time prediction involves a combination of data cleaning, feature engineering, model selection, training & evaluation. With proper implementation and fine-tuning, the model can accurately predict the ticket resolution time, thereby helping IT teams to work more efficiently and effectively.
Building a machine learning model to predict ServiceNow ticket resolution time prediction involves several steps, which include:
1.	Data Collection: Collecting relevant data such as ticket type, priority, category, description, and resolution time from the ServiceNow system.
2.	Data Cleaning and Preprocessing: Cleaning and preprocessing the data to remove any irrelevant data, missing values, and outliers.
3.	Feature Engineering: Creating new features that can be used to improve the accuracy of the model such as ticket age, ticket complexity, and ticket status.
4.	Splitting Data: Splitting the data into training and testing sets to evaluate the performance of the model.
5.	Model Selection: Selecting an appropriate machine learning model that can be used to predict the ticket resolution time such as Random Forest, Gradient Boosting, or LSTM.
6.	Model Training: Training the selected model on the training dataset.
7.	Model Evaluation: Evaluating the performance of the model on the testing dataset using metrics such as Root Mean Squared Error (RMSE) & R-squared. If time is in buckets then Accuracy, F1, Precision, Recall & etc 
8.	Hyperparameter Tuning: Optimizing the performance of the model by fine-tuning the hyperparameters such as learning rate, number of trees, and maximum depth.

Data Source: Coca-cola service now data (Time period: Jun 2021 – Aug 2021)

Code Flow: 
1)	Data Pre-processing:
I.	Check for missing values for all the columns available
II.	Drop unimportant columns which have high missing value percentage
III.	Then drop rows having missing value as data is sufficient for model building
IV.	Remove duplicates
V.	Filter columns which are useful for model building & consider only resolved tickets
VI.	Check frequency count for each class of categorical variable & drop class having <50 frequency count as model won’t get sufficient class data to learn
VII.	Drop duplicated ticket numbers & keep unique tickets
VIII.	Calculate time required to solve each ticket
IX.	Remove negative time values as it doesn’t make sense to predict negative time 
X.	Detect outliers in time & treat with IQR method 
XI.	Label encode categorical variables

2)	Model Building: Random Forest
I.	Divide data into train & test in the ratio of 80:20 respectively
II.	Build random forest model with parameter ((n_estimators = 1000, max_features = 'sqrt', max_depth = 5)
III.	Calculate R2 for both train & test
IV.	As accuracy is low, do parameter tuning using RandomizedSearchCV
V.	Still model accuracy is low hence its better to convert numeric time into different bucket based on time distribution 
VI.	Based  on distribution convert time into 5 categories i.e 0-5mins, 6-10mins, 10-20mins, 21-45mins & more than 45mins

3)	Model Building: LSTM

I.	Convert ticket description column into sequence of vectors 
II.	Apply padding over created vectors (As we are dealing with text data. it is important for us to maintain fixed array length of each sequence. we do padding to obtain the same text sequence. Padding is a technique which add zero if the sequence length is less than the fixed length)
III.	Concat pad sequences and rest of the variables into dataframe
IV.	Import external glove word embedding to use it over LSTM
V.	Initiate sequential layer for LSTM model and add dropout & embedding layers
VI.	Mention model checkpoints & optimise the learning rate
VII.	Train model for 50 epochs 
VIII.	Save model to local machine & load model calculate accuracy 
IX.	Calculate train & test accuracy along with recall, precision & F1 score (Model accuracy is between 50-60%)
X.	Rebuild model same model without considering ticket description column ( Model accuracy slightly improved)
