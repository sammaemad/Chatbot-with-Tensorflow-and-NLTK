# NLP ChatBot

A simple AI-powered chatbot built using Python, TensorFlow (Keras), and NLTK.  
The chatbot uses Natural Language Processing (NLP) and a Neural Network classifier to understand user input and respond with appropriate answers based on predefined intents.

## Project Structure

- `bot.ipynb` - Jupyter notebook containing code for data preprocessing, model training, and evaluation.
- `intents.json` - JSON file defining conversation intents, patterns, and responses.
- `chatbot_model.h5` - Trained model file saved in HDF5 format.
- `README.MD` - This file.

## Features

- Natural Language Processing with **NLTK**
- Intent classification using **TensorFlow / Keras**
- Customizable dataset (`intents.json`)
- Text preprocessing (tokenization + lemmatization)
- Neural network model for predicting user intent
- Randomized responses for more natural conversations
- Easy to extend with new intents

## How the Chatbot Works

The chatbot processes user messages through the following steps:

1. **User Input**
   - The user types a message.

2. **Text Preprocessing**
   - Tokenization
   - Lowercasing
   - Lemmatization
   - Conversion to Bag-of-Words

3. **Model Prediction**
   - A trained neural network predicts the **intent tag**.

4. **Response Generation**
   - The chatbot selects a random response from the matched intent.

## Requirements

- Python 3.7 or later
- TensorFlow/Keras
- NLTK
- NumPy
- scikit-learn


## Setup

1. Clone the repository:
    ```bash
    git clone <https://github.com/sammaemad/Chatbot-with-Tensorflow-and-NLTK.git>
    cd NLPChatBot
    ```
2. Install dependencies as shown above.
3. Ensure `intents.json` is populated with your conversation data.

## Training the Chatbot

Open `bot.ipynb` and run the cells to preprocess the data, train the model, and save it to `chatbot_model.h5`. The notebook contains detailed steps including tokenization, stemming, encoding, and model architecture.

## Using the Chatbot

Once the model is trained and saved, you can load it in a Python script or notebook and use it to predict responses based on user input. The notebooks show example usage:

```python
from tensorflow.keras.models import load_model
import json
import random

model = load_model('chatbot_model.h5')
with open('intents.json') as file:
    intents = json.load(file)

# Example function to get a response:
def get_response(msg):
    # preprocess input, predict tag, select a random response from intents
    pass
```

## Notes

- Keep the `intents.json` updated with more patterns and responses to improve the chatbot.
- The model architecture and hyperparameters can be adjusted in the notebook.

