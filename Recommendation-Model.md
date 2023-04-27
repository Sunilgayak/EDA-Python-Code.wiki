Recommendation Model   

Objective:  Developed a content based recommendation model using glove model which recommends the resolution notes of the tickets to the users. 
A content-based recommendation system recommends solutions to a user by considering the similarity of ticket description. It identifies the similarity between the solutions based on its description. It also considers the user's previous ticket history in order to recommend a similar solutions.
Data Source:  Networking team (Internal IT team), they provide the work notes for the respective tickets.

Data Preparation: Dropping of unwanted columns and data cleaning is performed on required columns.

Programming Tools: Python

Environment: Linux VM (10.10.40.56)
                    Credentials: user: root, password: pass@123

Technology/Methodology: Glove embedding, word2vec,cosine similarities, Flask API, NGINX & Gunicorn

Model Building:  
As ticket description is text, it is difficult to handle raw text data and it only understands the data in numeric form. In order to make it understand, we need to convert the raw text into numeric form. This can be achieved with the help of NLP by converting the raw text into vectors using word2vec.

 A cosine similarity measure was used to find the similar ticket description to suggest resolution notes.

Data cleaning:
1. Convert the data into lower case
2. Replacing unwanted data with space " "
3. Then append the obtained output into list
4. Covert the list into set to check the unique count of the sentences

Implementation of Glove model

Glove is an unsupervised learning algorithm for obtaining vector representations for words
Training is performed on aggregated global word-word co-occurrence statistics from a corpus.

This is achieved by mapping words into a meaningful space where the distance between words is related to cosine similarity.

Follow the below steps for implementation

1. Importing keyed vectors, word2vec from genism models
2. Defining the parameters for Word2Vec
3. Prioritizing the words repeated more than once using build_vocab ()
4. Also import glove2word2vec from genism library
 
I.Gensim word2vec

Genism provides the Word2Vec class for working with a Word2Vec model. 
Learning a word embedding from text involves loading and organizing the text into sentences and providing them to the constructor of a new Word2Vec () instance


Converting Glove2word2vec

Glove 6b 100d

1. Converting glove 6b 100d glove2word2vec into word2vec in order to obtain the number of key value pairs in the data
2. Loading the embedding
3. Word2vec format consists of word embedding where for following are the parameters:

Binary is a Boolean indicating whether the data is in binary word2vec format.

lockf is a lock-factor value to be set for any imported word-vectors; 
the default value of 0.0 prevents further updating of the vector during subsequent training. 
Use 1.0 to allow further training updates of merged vectors.

4. After defining the parameters, the trained word vectors are stored in keyed vectors
5. Saving the model as into the instance as model_2.wv format (custom_glove.txt)

Function to load glove model

1. Define an empty set
2. Load the model i.e. custom_glove.txt
3. In the function, we are separating key value pairs by splitting them accordingly.
4. Later on appending the keys i.e. words into empty set i.e. set-words
5. Now we have all the required key words in set-word
6. Calling the model function with updated glove.

Saving model to pickle file

1. Here we are creating a pickle file in order to avoid calling of loadglovemodel every time. 
2. Loading and dumping the pkl file

Saving all the words appended

1. In the next step we are also dumping the set words into the pickle words
2. Loading and dumping the pkl file

Model Deployment:

Data pipeline

1. Importing required libraries for implementation of API.
2. Now read and load the pickle file (simi_model.pkl)
3. Next read the data_use_API_1.txt which consists of the data i.e., ticket description, work notes, clean description, set_words
4. After which convert set words into list and save them into ticket_desc variable.
5. Clean the description which comes as an input

1. This file consists of ticket description, work notes and clean description (after cleaning the ticket description)
2. Converting the clean description into list
3. Create an empty list
4. Split the sentences and check whether they are in set words or not
5. After which they are appended.
6. Now load the model which consists of 4 columns ticket description, clean description, work notes, set words.

Flask creation

1. Define a function for flask creation.
2. Create a function where it consists of a method in which we are getting a description as an input and saving that into desc variable.
3. Now call the clean_desc () to clean the description which came as an input.
4. Considering the list of set words aside and desc aside convert them to vector format to find the cosine similarity between the user description & cleaned description.
5. Now using sort method list out the top 3 results.
6. Append the top3 results into the list.
7. Now it recommends clean_desc and work notes of the top3 index values.


Webframe work for model deployment in VM

NGINX & Gunicorn is utilised to deploy the API in 10.10.40.56 virtual machine. 
Path for deployed model is /home/elasticsearchuser/src

Link for article used for deployment - https://faun.pub/deploy-flask-app-with-nginx-using-gunicorn-7fda4f50066a


     



