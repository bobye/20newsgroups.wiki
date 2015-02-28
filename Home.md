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
| BoW1 | 0.82345 | 0.81543 | 0.82132 | stop words removed (SWR)
| BoW2 | 0.79734 | 0.78829 | 0.79439 | SWR + no shown in GoogleNews removed (word2vec)
| BoW3 | 0.81039 | 0.80196 | 0.80759 | SWR + no shown in Wikipedia removed (glove)


Clustering based on BoW3

| Method | AMI | ARI | Comments |
|--------|-----|-----|----------|
| LDA-20 | 0.324 | 0.173 | default gensim, 50 loops |
