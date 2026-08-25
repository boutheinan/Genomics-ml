# DNA Gene Family Classifier

Classifying human DNA sequences into gene families using Machine Learning.

## Problem
Given a raw DNA sequence, predict which of 7 gene 
families it belongs to.

## Dataset
- 4,380 human DNA sequences
- 7 gene families: G protein, Tyrosine kinase, Tyrosine phosphatase, 
  Synthetase, Synthase, Ion channel, Transcription factor

## Approach
1. K-mer encoding — break each DNA sequence into non-overlapping 3-letter 
   chunks (codons)
2. CountVectorizer — convert chunk frequencies to numerical features
3. Random Forest Classifier

## Results
- Accuracy: 80%
- Best performing class: Transcription factor (recall 95%)
- Hardest class: Ion channel (recall 67%)

## Tools
Python, pandas, scikit-learn, matplotlib
