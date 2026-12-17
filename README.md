# GPT-2 Next-Token Prediction

## Project Overview
This project demonstrates next-token prediction and text generation using the pretrained GPT-2 (Generative Pre-trained Transformer 2) language model.

GPT-2 predicts the next token based on the input text by learning patterns and relationships in language.

## Technologies Used
- Python
- PyTorch
- Hugging Face Transformers
- GPT-2
- Google Colab

## Features
- Load a pretrained GPT-2 model.
- Tokenize input text.
- Predict possible next tokens.
- Display next-token prediction probabilities.
- Generate text based on user-provided prompts.

## How It Works
1. Provide an input sentence or prompt.
2. Tokenize the input using the GPT-2 tokenizer.
3. Pass the tokens to the pretrained GPT-2 model.
4. Calculate the probabilities of possible next tokens.
5. Generate additional text using the model.

## Example
**Input:** `Artificial intelligence is`

**Output:** The model predicts possible next tokens and can generate a continuation of the input.

## Installation

```bash
pip install transformers torch
```

## Run the Project
Open the notebook `GPT2_Next_Token_Prediction.ipynb` using Google Colab or Jupyter Notebook and execute the cells.

## Learning Outcomes
- Understanding transformer-based language models.
- Learning tokenization and next-token prediction.
- Working with pretrained GPT-2 models.
- Exploring text generation using Python and PyTorch.

## Author
Narapureddy Chandrakanth
