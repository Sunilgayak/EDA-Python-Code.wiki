	Spirit Chatbot Conversation Classification

Business Context: Chatbot conversations can be classified as matched or not matched based on how well the chatbot's response aligns with the user's input or query.
A conversation can be considered matched when the chatbot provides a relevant and accurate response that directly addresses the user's question or request. For example, if a user asks a chatbot for the weather forecast for the day, a matched response would be one that provides the current weather conditions for the user's location.
On the other hand, a conversation can be considered not matched when the chatbot's response is irrelevant or does not directly address the user's input or query. For example, if a user asks a chatbot for the weather forecast and the chatbot responds with a joke or an unrelated fact, the conversation would be considered not matched.
It is important for chatbots to provide matched responses as it enhances the user experience and increases user satisfaction with the service. Therefore, chatbot developers often employ techniques such as natural language processing (NLP) and machine learning algorithms to train chatbots to provide more accurate and relevant responses.

Objective: Build a NLP based machine learning model to classify chatbot conversations as matched and not matched is to improve the overall performance and accuracy of the chatbot. Chatbot developers can leverage NLP model predictions to re train the chatbot for not matched cases. This helps operation team not to do manual checks for every chatbot conversations to identify not-matched responses.

Data Collection: Operation/chatbot team will provide conversation data in tabular format with labels (Matched/Not matched)

Data Cleaning: Append month level aggregated data. Consider important columns for model building such as resolved query, speech, intent name, confidence score & label.

Data Pre Processing: 
1.	Drop missing values in status column (Label) 
2.	Do spell check for status column & make it to binary class
3.	Drop Duplicates
4.	Merge resolved query & speech column and perform tokenization, remove stop words, make smaller case, etc
5.	Label encoding for Intent name column 
6.	Split data into train & test 

Convert text to vector: It is necessary to convert text fields into vector matrix to for model training. Following steps were performed to do this
1.	Use counter to identify the unique words we have in the text column.
2.	Convert to sequence of vectors through ‘tokenizer.texts_to_sequences’ function
3.	Apply padding over vectors sequence to make constant vector shape for each row 
4.	Concat text column, intent name & confidence score for both test & train

Embedding layers: This layer maps input information from a high-dimensional to a lower-dimensional space, allowing the network to learn more about the relationship between inputs and to process the data more efficiently.
1.	Import glove model and extract words & vectors
2.	Get glove vector mapping for existing vector matrix

Model Building: Build bidirectional LSTM model over train data
1.	Initialise sequence layer & add embedding layer, bidirectional LSTM layer and dropout layer for avoiding overfitting of the model
2.	Major parameters used are optimizer = ‘Adam’, loss='binary_crossentropy', activation='sigmoid' in final layer
3.	Run model for 50 epochs and visualise accuracy & loss through graph

Model Validation:  
1.	Dump model in Json format & its weights in .h5 file format. Save tokenizer & label encoded intent name values in pickle file
2.	Load model back & perform validation using metrics like Accuracy, F1 score, Sensitivity & Precision
3.	Model accuracy is more than 90%  and no major bias observed between precision & recall hence model is good
4.	Set right cut off P value with help of ROC curve

