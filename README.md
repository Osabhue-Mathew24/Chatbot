

Organisational Chatbot

An NLP-based FAQ chatbot that matches user questions to the most relevant answer from an existing set of company dialogue, built with NLTK, TF-IDF, and Streamlit.


Overview

Organisations often have a set of frequently asked questions and their existing answers (e.g., from real customer service dialogue), but no easy way to serve those answers automatically. This project builds a chatbot that preprocesses an existing Q&A dataset (a Samsung customer service dialogue transcript) and uses TF-IDF with cosine similarity to match new user questions to the most relevant existing answer.

Dataset

The chatbot is built on Samsung Dialog.txt, a customer-service style conversation between a customer and a Samsung sales agent. The script parses this into question/answer pairs:


Question: each customer line
Answers: the corresponding sales agent response


Features


Preprocesses the Q&A dataset using tokenization and lemmatization (NLTK)
Vectorizes all questions using TF-IDF
Matches new user input to the most similar existing question using cosine similarity, then returns its paired answer
Handles greetings and exit phrases (e.g., "hi", "thank you", "bye") with randomized, friendly responses rather than running them through the similarity matcher
Interactive chat interface built with Streamlit's native st.chat_input and st.chat_message components
Displays project background information directly in the app


Tech Stack


Python
NLTK — sentence tokenization, word tokenization, lemmatization
Scikit-learn — TF-IDF vectorization, cosine similarity
Pandas / NumPy — data handling
Streamlit — chat interface


Project Structure

Chatbot/

├── chatbot.py                          # Streamlit app

├── chatbot.ipynb                       # Notebook version / development

├── Samsung Dialog.txt                  # Source Q&A dialogue data

├── pngwing.com (1).chatbot_icon.png     # App icon

├── requirements.txt                     # Project dependencies



How to Run Locally

bash# Clone the repository
git clone https://github.com/Osabhue-Mathew24/Chatbot.git
cd Chatbot

# Install dependencies
pip install -r requirements.txt

# Download required NLTK data (one-time setup)
python -c "import nltk; nltk.download('stopwords'); nltk.download('punkt'); nltk.download('wordnet'); nltk.download('punkt_tab')"

# Run the app
streamlit run chatbot.py



How It Works


Samsung Dialog.txt is loaded and split on : to separate the speaker label from their line, then filtered into two aligned lists: Customer lines (Questions) and Sales Agent lines (Answers)
Each question is preprocessed: sentence-tokenized, then each sentence is word-tokenized, lowercased, and lemmatized (keeping only alphanumeric tokens)
All preprocessed questions are vectorized using TF-IDF to build a reference corpus
The interface uses a two-column layout: the chat itself on one side, a chatbot icon image on the other
When a user submits a question via the chat input:

If it matches a greeting or exit phrase, the bot responds with a greeting/farewell message
Otherwise, the input is preprocessed and vectorized the same way, then compared against the corpus using cosine similarity, and the answer paired with the most similar existing question is returned





Known Limitations


The chatbot can only answer questions similar to what already exists in the source dialogue — it has no general knowledge or ability to generate novel responses
Since the dataset is a single sample conversation, the range of topics it can meaningfully respond to is limited to what appears in that dialogue
The greeting and farewell messages are chosen randomly once when the app starts, not freshly for each message — so the same greeting/farewell will repeat for every matching message until the app is rerun
There's no similarity-score threshold: the bot always returns its closest match via argmax, even if that match is a poor fit for the user's actual question


Future Improvements


Fix the greeting/farewell randomization to re-roll on each matching message, rather than being fixed once at app startup
Train on a larger, more diverse FAQ/dialogue dataset to broaden topic coverage
Add a similarity-score threshold, so the bot can respond with "I'm not sure, could you rephrase?" instead of always returning its best (possibly irrelevant) match
Experiment with more advanced NLP techniques (e.g., sentence embeddings) instead of TF-IDF for better semantic matching
Deploy the app publicly (e.g., Streamlit Community Cloud) and link it here




Author

Matthew Osabhue Iyasele


Email: mathewiyasele@gmail.com
