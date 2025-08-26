## Deep Learning NLI solution inspired by a Bi-LSTM architecutre 

This project contains code for training and running a Bidirectional LSTM (Bi-LSTM) model for Natural Language Inference (NLI) tasks. The model determines whether a hypothesis is entailed by a given premise.

### Project Structure

- [`dl_solution`](dl_solution): Sub-folder containing work relating to this solution
- [`dl_solution/BiLSTM_training.ipynb`](dl_solution/BiLSTM_training.ipynb): Notebook for training the Bi-LSTM model
- [`dl_solution/BiLSTM_demo.ipynb`](dl_solution/BiLSTM_demo.ipynb): Notebook for running inference with the trained Bi-LSTM model
- [`dl_solution/BiLSTM_model_card.md`](dl_solution/BiLSTM_model_card.md): Documentation of the model architecture and specifications

### Data Requirements
- NLI dataset
- GloVe embeddings (300 dimensions)

### Notebook Descriptions

#### Training and Evaluation Notebook (`BiLSTM_training.ipynb`)
This notebook:
- Imports necessary libraries and sets up the environment
- Loads and preprocesses training and validation data
- Loads GloVe embeddings
- Defines the Bi-LSTM model architecture
- Trains the model with early stopping and checkpointing
- Evaluates model performance
- Saves the trained model

#### Inference Notebook (`BiLSTM_demo.ipynb`)
This notebook:
- Imports necessary libraries
- Loads test data and the trained model
- Preprocesses test data
- Performs inference on test data
- Displays example predictions
- Saves predictions to a CSV file

### Usage

#### Training the Model

1. Obtain 300D GloVe embeddings, as well as the training and validation data in the required format.
2. Open `BiLSTM_training.ipynb` in a Jupyter Notebook environment
3. Ensure the file paths for the Training Data, Validation Data and GloVe Embeddings are correct
4. Run all cells in the notebook
5. The trained model will be saved as `best_model.keras`
6. Predictions for the Validation Data will be saved as `predictions.csv`

#### Running Inference

1. Load the trained model and test data
2. Open `BiLSTM_demo.ipynb` in a Jupyter Notebook environment
3. Ensure the file paths for the Test Data and Trained model are correct
4. Run all cells in the notebook
5. Predictions will for the Test Data be saved as `predictions.csv`


#### Notes

The trained Bi-LSTM model can be found at:
[Bi-LSTM model](https://kaggle.com/datasets/a6e503410875ead91a1c28e2113b713c8987678d03e392ea677a6154fa36118c)


