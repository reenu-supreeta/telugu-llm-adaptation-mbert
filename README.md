# Enhancing Telugu Language Understanding in Multilingual LLMs

This project explores adapting multilingual BERT (mBERT) for the low-resource Telugu language
using parameter-efficient adapters and knowledge integration from structured and unstructured sources.

⚠️ Note: Due to GPU limitations, experiments were executed across multiple Kaggle accounts
as part of a collaborative academic project.

---

## Project Overview
- Base Model: mBERT
- Language: Telugu (low-resource)
- Methods:
  - Language adapters
  - Task adapters
  - Knowledge graph integration
  - Adapter fusion

---

## My Contributions
I was directly involved in:
- Designing and training **ConceptNet-based language adapters**
- Implementing **WordNet-integrated mBERT adapters**
- Performing **adapter fusion experiments** combining:
  - Wikipedia
  - ConceptNet
- Analysis and comparison of structured vs unstructured knowledge integration

---

## Collaborative Notebooks (Kaggle)

### Language & Knowledge Adapters
- ConceptNet Language Adapter  
  https://www.kaggle.com/code/reenusupreetavemu/conceptnet-language-adapter

- WordNet mBERT Adapter  
  https://www.kaggle.com/code/reenusupreetavemu/wordnet-mbert

### Task Adapters
- Task Adapter (Myagnasree)  
  https://www.kaggle.com/code/myagnasree/task-adapter

- Wikipedia Task Adapter  
  https://www.kaggle.com/code/myagnasree/wikipedia-task-adapter

### Fusion & Evaluation
- mBERT Fusion (Wiki + ConceptNet)  
  https://www.kaggle.com/code/reenusupreetavemu/mbert-fusion-wiki-cn

### Base Experiments
- Initial mBERT Setup  
  https://www.kaggle.com/code/laharikethu/mbert

---

## Tools & Technologies
- Python
- Hugging Face Transformers
- mBERT
- AdapterHub
- Kaggle Notebooks
- ConceptNet
- Telugu WordNet

---

## Notes
This repository serves as a **central documentation hub** linking all experiments and results.
All notebooks are publicly accessible and reproducible via Kaggle.
