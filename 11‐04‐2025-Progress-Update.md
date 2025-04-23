I've made a csv file with what I felt like was the relevant metadata from all the articles I've scraped from NeurIPS, ACL and CVPR. 
* ['Key', 'Item Type', 'Publication Year', 'Author', 'Title', 'Publication Title', 'DOI', 'Url', 'Abstract Note', 'Date', 'Conference Name', 'source_file']

Futhermore, I've added some additional columns that I find relevant to my project:
* 'Field' = what the intended subject matter of the database is, e.g. chemistry, medicine, pose recognition.
* 'Novel Database' = whether the article introduces a novel database, builds on an existing database or doesn't introduce any new data. 
* 'Representativity Mentions' = some kind of recap of representativity language present in the article. Not sure if it should just be and integer or more in depth.
* 'Similarity Mentions' = same as above, but for similarity language.
* 'Diversity Mentions' = same as above, but for diversity language.
* 'Notes' = Random notes that might have value – maybe only for my own benefit during writing, in which case I will get rid of it in the final version. 

I've also been coding/annotating a few articles in NVivo. So far, I have 7 codes:
* 'Representativity': Sections that refer to claims about the representative nature of the dataset, using variations of the word 'represent'.
* 'Representativity language': Sections that talk about representativity without using the specific wording.
* 'Similarity': Sections that claim any sort of similarity between the dataset and other data or phenomena, using variations of the word 'similar'.
* 'Similarity language': Sections that refer to similarity without using the specific wording.
* 'Diversity': Sections that describe any sort of diversity qualities of the dataset, using variations of the word 'diverse'.
* 'Diversity language': Sections that talk about diversity without using the specific wording.
* 'Interesting and-or relevant': Random sections that seem worth noting, eg. sections pertaining to the database being a 'living review'.

CSV:
[cleaned_dataset_v1.csv](https://github.com/user-attachments/files/19709607/cleaned_dataset_v1.csv)
