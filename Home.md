Welcome to the 20newsgroups wiki!
I am learning NLP related materials and adding new datasets for document clustering. 

## Get started
- Python tools
  http://radimrehurek.com/gensim/tutorial.html
- Word2Vec

## Statistical Method
- Tf-idf
- Dirichlet Distribution and Dirichlet Process

## Experiments
### Datasets

### Baselines

| Methods | Accuracy | Macro Recall | Macro Precision | Comments |
|---------|----------|--------------|-----------------|----------|
| BoW | 0.82345 | 0.81543 | 0.82132 | stop words removed (SWR)
| BoW | 0.79734 | 0.78829 | 0.79439 | SWR + word2vec no shown in GoogleNews removed 
| BoW | 0.81039 | 0.80196 | 0.80759 | SWR + glove no shown in Wikipedia removed