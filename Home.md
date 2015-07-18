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

### Linear classifications

| Version | Test Accuracy | Test Macro Recall | Test Macro Precision | Comments | Dimension | Tokens     |
|---------|----------|--------------|-----------------|----------|------------|------------|
| BoW-1   | 0.82345 | 0.81543 | 0.82132 | stop words removed | 60883 | 2,424,543
| BoW-2   | 0.79734 | 0.78829 | 0.79439 | BoW-1 join GoogleNews (Word2Vec) | 37082 | 2,232,813
| BoW-3   | 0.81039 | 0.80196 | 0.80759 | BoW-1 join English Gigaword-5 (Glove) | 45917 | 2,336,962
| BoW-4   | 0.81492 | 0.80670 | 0.81264 | BoW-1 join SkipGram | 48001 | 2,353,783
| Word2Vec | 0.70100 | 0.68687 | 0.68839 | BoW-2 | 300 |
| Glove    | 0.70726 | 0.69494 | 0.69621 | BoW-3 | 300 |
| SkipGram| 0.73205 | 0.71809 | 0.72171 | BoW-4 | 400 |


### Clustering results on BoW-3 (20newsgroup with vocabulary joining English Gigaword-5)

| Method | AMI | ARI | Comments | Timing |
|--------|-----|-----|----------|--------|
| Tf-Idf | 0.44745(0.01567) |  0.15078(0.02254) | 40 clusters
| LDA | 0.32584    | 0.16025    | 60 topics, 100 passes, 20 clusters
| LDA+Naive | 0.32873 | 0.18686| alpha=0.1, beta=0.01, 50 passes, 20 topics |
| Glove | 0.29702 | 0.16992 | 300 dim, 10 clusters |
| Glove | 0.33252 | 0.1888 | 300 dim, 15 clusters |
| Glove | 0.35342 | 0.18514 | 300 dim, 20 clusters |
| Glove | 0.35986 | 0.19807 | 300 dim, 30 clusters |
| Glove | 0.3443 | 0.17641 | 300 dim, 40 clusters |
| Glove+AD2 | 0.417523 | 0.259567 | m=64, 20 clusters (7/20 with documents < 13) | 20800 sec (44 iterations, 16 cores, ~4GB)
| Glove+AD2 | 0.461009 | 0.281280 | m=64, 30 clusters (5/30 with documents < 20) | 27172 sec (45 iterations, 16 cores, ~4GB)
| Glove+AD2 | 0.446356 | 0.283784 | m=64, 40 clusters (13/40 with documents < 17) | 37272 sec (61 iterations, 16 cores, ~4GB)

### Clustering results on BoW-3 (non-preprocessed, 20newsgroup with vocabulary joining English Gigaword-5)

| Method | AMI | ARI | Comments | Timing |
|--------|-----|-----|----------|--------|
| Glove+AD2 | 0.43485 | 0.25930 | m=64, 20 clusters (1/20 with documents < 10) | 26723 sec (86 iterations, 16 cores, ~14GB)
| Glove+AD2 | 0.44618 | 0.27651 | m=64, 30 clusters (11/30 with documents < 20) | 13702 sec (39 iterations, 16 cores, ~14GB)
| Glove+AD2 | 0.48113 | 0.29007 | m=64, 40 clusters (16/40 with documents < 10) | 15513 sec (36 iterations, 16 cores, ~14GB)

### Clustering results on BoW-4 (20newsgroup with vocabulary joining Wikipedia)
| Method | AMI | ARI | Comments | Timing |
|--------|-----|-----|----------|--------|
| Tf-Idf | 0.43164(0.01795) | 0.14591(0.02389) | 20 clusters
| LDA |  0.33564  |  0.16385  | 100 topics, 100 passes, 20 clusters
| LDA+Naive | 0.34544 | 0.18320 | alpha=0.1, beta=0.01, 50 passes, 20 topics |
| SkipGram | 0.30548 | 0.15756 | 400 dim, 10 clusters |
| SkipGram | 0.36813 | 0.20385 | 400 dim, 15 clusters | 
| SkipGram | 0.39828 | 0.21231 | 400 dim, 20 clusters |
| SkipGram | 0.37887 | 0.20464 | 400 dim, 30 clusters |
| SkipGram | 0.35380 | 0.18059 | 400 dim, 40 clusters |
| SkipGram+AD2 | 0.475436 | 0.288545 | m=100, 20 clusters (1/20 with documents < 5) | 35835 sec (28 iterations, 16 cores, ~5GB)
| SkipGram+AD2 | 0.477141 | 0.274106 | m=100, 30 clusters (4/30 with documents < 10)  | 40842 sec (29 iterations, 16 cores, ~5GB)
| SkipGram+AD2 | 0.455353 | 0.278229 | m=100, 40 clusters  | sec (iterations, 16 cores, ~5GB)

### Clustering results on BoW-4 (non-preprocessed, 20newsgroup with vocabulary joining Wikipedia)
| Method | AMI | ARI | Comments | Timing |
|--------|-----|-----|----------|--------|
| SkipGram+AD2 | 0.48020 | 0.29280 | m=100, 20 clusters (1/20 with documents < 5) | 52566 sec (99 iterations, 16 cores, ~20GB)
| SkipGram+AD2 | 0.48631 | 0.29703 | m=100, 30 clusters (4/30 with documents < 10)  | 51337sec (43 iterations, 16 cores, ~20GB)
| SkipGram+AD2 | 0.45237 | 0.26890 | m=100, 40 clusters  (6/40 with documents < 10) | 23875 sec (29 iterations, 16 cores, ~20GB)