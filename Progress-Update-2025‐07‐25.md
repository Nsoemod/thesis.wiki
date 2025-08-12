* Who did you help this week?
    * N/A.

* What helped you this week?
    * Going to the library to study.

* What did you achieve?
    * Researched possible notions to look for, for 'diversity' and 'similarity'.
    * Re-annotated and annotated articles with updated codes.

* What did you struggle with?
    * Staying focused and being certain that what I am doing makes sense.

* What would you like to work on next week?
    * Coding articles in NVivo.
    * Maybe start writing a bit on the thesis.

* Where do you need help from Veronika?
    * Feedback on whether the identified notions for 'diversity' and 'similarity' seem reasonable.

* What are the agreements after this meeting? (to fill in after the meeting)
    * Use openreview.net API to download NeurIPS2024 Benchmarks and Datasets track articles WITH keywords
    * Search fulltext of all articles for mentions of representativity, diversity and similarity words
        * Do some data analytics on results
    * Do some analytics/visualization on keywords (wordcloud, e.g.)
    * Start thesis article on overleaf -> write results there


## Identified Notions

### Representability
* Assertive acclaim
    * Claiming representativeness without justification

* Absence or presence of selective forces
    * Suggesting a sample is representative if it is chosen randomly, without the presence of any forces to select or de-select specific observations – the inverse belief can also be held.

* Miniature of a population
    * Sample mimics population distribution

* Observation 'typical' or 'ideal' of (sub)population
    * Single observations are representatives of a group in the population. The representatives are e.g. approximated by the mean, median or mode of the group

* Coverage of population
    * Sample provides coverage by broadly representing the heterogeneity/diversity of the population

* Referene to a sampling method
    * Special notion specified in context of sampling method - "With this notion, the term ’representative sample’ in itself becomes a ’vague term’, and the exact meaning is specified in the context."

* Copycat
    * Synthetic data created for balanced coverage of real-world dataspace

* No notion
    * No explanation of what the data represents

source:  
1. "Data Representativity for Machine Learning and AI Systems", https://arxiv.org/abs/2203.04706

### Diversity

* Combinatorial
    * Evaluating diversity based on combinatorial information.

* Geometric
    * Evaluation of diversity by volumetric perspective (data points as vectors in a space)

* Incidental
    * Diversity in not the goal, but a means to an end - e.g. reducing redundancy

* Intentional
    * Diversity as an explicit goal

* Assertive acclaim
    * Claiming diversity without justification

* No notion
    * No explanation of how the data is diverse


sources:
1. "Data Representativity for Machine Learning and AI Systems", https://arxiv.org/abs/2203.04706
2. "How to be Fair and Diverse?", https://arxiv.org/abs/1610.07183


### Similarity

* Combinatorial
    * Evaluating similarity based on combinatorial information (feature-based).

* Geometric
    * Evaluation of similarity by volumetric perspective (data points as vectors in a space)

* Novelty function
    * Similarity function specialized to the present data (might never be relevant?)

* Assertive acclaim
    * Claiming similarity without justification

* No notion
    * No explanation of how the data or data points are similar


sources:
1. "A Survey of Binary Similarity and Distance Measures", https://www.iiisci.org/journal/pdv/sci/pdfs/gs315jg.pdf
2. "A Survey on Metric Learning for Feature Vectors and Structured Data", https://arxiv.org/abs/1306.6709
