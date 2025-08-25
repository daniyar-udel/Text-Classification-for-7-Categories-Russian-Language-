# NLP Text Classification for 7 Categories (Russian Language)

## Project Overview
This project develops a Natural Language Processing (NLP) model for **text classification in Russian**.  
The task is to automatically classify user responses related to credit payments into **7 categories** using a fine-tuned **BERT model**.

**Categories:**
- 0 – Will pay  
- 1 – Won’t pay  
- 2 – Can’t understand answer  
- 3 – 3rd party  
- 4 – Didn’t take a credit  
- 5 – Fraud  
- 6 – Other  

## Dataset
- Source: `NLP_data_final_300.xlsx`  
- ~300 labeled text samples.  
- Preprocessing includes:
  - Removing punctuation and lowercasing.
  - Filtering invalid entries.
  - Train/test split: 75% train, 25% test.

## Methodology
**Preprocessing:**
- Clean text (remove special characters and normalize).  
- Tokenization with **BERT tokenizer**.  
- Conversion to tensors for PyTorch DataLoader.  

**Modeling approach:**
- **BERT (BertForSequenceClassification)** fine-tuned on the dataset.  
- Number of classes: 7.  

**Training setup:**
- Framework: PyTorch + Hugging Face Transformers.  
- Optimizer: AdamW.  
- Batch training with GPU support.  
- Loss: Cross-Entropy.  

**Evaluation metric:**
- Accuracy.  
- Precision, Recall, F1-score (per class).  

## Results
The fine-tuned **BERT model** achieved strong performance across most categories, with the classification report showing balanced precision and recall.  
This confirms the suitability of transformer-based architectures for small, domain-specific datasets in Russian.  

## Business Impact
- Automates classification of customer responses in credit-related interactions.  
- Reduces manual work for operators.  
- Improves efficiency of customer support and fraud detection.  
- Provides a foundation for scalable NLP-driven customer analytics in the financial sector.  

   ```bash
   pip install pandas numpy torch scikit-learn transformers tqdm
