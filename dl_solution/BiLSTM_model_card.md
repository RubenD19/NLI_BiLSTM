---
{}
---
language: en
license: cc-by-4.0
tags:
- Pairwise text classification
---

# Model Card for y09602rd-username2-NLI

<!-- Provide a quick summary of what the model is/does. -->

This is a Bidirectional LSTM (Bi-LSTM) model for Natural Language Inference (NLI) tasks. The model takes pairs of sentences (premise and hypothesis) as input and predicts whether the hypothesis is entailed by the premise.


## Model Details

### Model Description

<!-- Provide a longer summary of what this model is. -->

This model uses several Bi-LSTM layers, combined with attention, pooling and fully-connected layers to approach the task of Natural Language Inference. It is inspired by the [DR-BiLSTM](https://aclanthology.org/N18-1132/) architecture, with changes made to include several commonly used layers, such as attention and pooling, to adapt to the task. 

- **Developed by:** Ruben Devendra and Jordan Tran
- **Language(s):** English
- **Model type:** Supervised

### Model Architecture
- **Input Layer**: Takes premise and hypothesis text inputs
- **Text Vectorization**: Converts text to numerical sequences
- **Embedding Layer**: Uses pre-trained GloVe embeddings (300 dimensions)
- **Encoding Layers**:
  - Two Bidirectional LSTM layers
  - Attention mechanism for premise-hypothesis alignment
- **Comparison Layer**: Element-wise operations between premise and hypothesis representations
- **Inference Layers**:
  - Two Bidirectional LSTM layers
  - Dropout
  - Global max and average pooling
- **Classification Layers**:
  - Two Dense layers with ReLU activation
  - Dropout layers
  - Final sigmoid output layer


## Training Details

### Training Data

<!-- This is a short stub of information on the training data that was used, and documentation related to data pre-processing or additional filtering (if applicable). -->

24K premise-hypothesis sentence pairs from a closed dataset were used as training data. 

Preprocessing on the sentences is peformed using:
- Text cleaning (lowercase, contraction expansion, special character removal)
- Tokenization
- Lemmatization
- Stopword removal (optional)

### Training Procedure

<!-- This relates heavily to the Technical Specifications. Content here should link to that section when it is relevant to the training procedure. -->

#### Training Parameters

<!-- This is a summary of the values of general parameters used in training the model. -->

      - Optimizer: Adam
      - Loss: Binary Cross-Entropy
      - Early Stopping After 3 epochs
      - Random Seed: 1
      - Mixed Precision Training (float16)


#### Training Hyperparameters

<!-- This is a summary of the values of hyperparameters used in training the model. -->

      - Learning Rate: 7.5e-04
      - Batch Size: 256
      - Maximum Epochs: 15
      - Early Stopping After 3 epochs

#### Model Hyperparameters

<!-- This is a summary of the values of hyperparameters used in the model itself. -->

      - Encoding Layer Units: 512
      - Inference Layer Units: 512
      - Inference Dropout Rate: 0.3
      - Dense Layer Units: 512
      - Dense Dropout Rate: 0.5

#### Speeds, Sizes, Times

<!-- This section provides information about how roughly how long it takes to train the model and the size of the resulting model. -->


      - Overall training time: 15 minutes
      - Duration per training epoch: 70 seconds
      - model size: 170MB

## Evaluation

<!-- This section describes the evaluation protocols and provides the results. -->

### Testing Data & Metrics

#### Testing Data

<!-- This should describe any evaluation data used (e.g., the development/validation set provided). -->

6K premise-hypothesis pairs from a closed dataset were used as validation data. The same preprocessing was applied as training.

#### Metrics

<!-- These are the evaluation metrics being used. -->

      - Precision
      - Recall
      - F1-score
      - Accuracy
      - Confusion Matrix

### Experiments

Various combinations of training hyperparameters were tested, using the above metrics to evaluate the results. The optimal training hyperparameters obtained by this process are listed in the Training section. 

Furthermore, ablation studies were carried out to investigate the effects that different layers of the model had on the performance. We found that:
- Removing the attention layer decreased accuracy by ~1%
- Reducing the encoding to just one layer decreased accuracy by ~2%
- Eliminating either of the pooling layers diminished accuracy by ~0.5%
- Without any form of dropout, the accuracy dropped by ~3% on the validation set

### Final Results

The model obtained an F1-score of 71% and an accuracy of 71% on the validation set.

## Technical Specifications

### Hardware

      - Storage: At least 2GB
      - GPU: P100 16GB VRAM

### Software

      - Tensorflow 2.18.0
      - Pandas 2.2.3 
      - Numpy 1.26.4
      - Matplotlib 3.7.5
      - Nltk 3.2.4
      - Contractions 0.1.73
      - Scikit-learn 1.2.2
      - Seaborn 0.12.2

## Bias, Risks, and Limitations

<!-- This section is meant to convey both technical and sociotechnical limitations. -->

### Limitations
- Any input sentences longer than 50 words will be truncated by the model
- Model performance may vary slightly between runs due to non-deterministic operations
- Performance may be affected by out-of-vocabulary words

### Ethical Considerations
- The model inherits biases present in the training data
- Performance may vary across different domains or text styles



## Additional Information

<!-- Any other information that would be useful for other people to know. -->

The model was trained on both the training and validation set after the hyperparameters were determined.    