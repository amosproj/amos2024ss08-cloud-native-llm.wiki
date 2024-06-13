

- **Question Summary**: Research and select an appropriate Named Entity Recognition (NER) tool or library to enhance the quality of our training data. The goal is to ensure the model better understands CNCF-specific knowledge. The process should:
  - Evaluate potential NER tools such as [Transformers by HuggingFace](https://huggingface.co/docs/transformers/main/en/task_summary#token-classification), [spaCy](https://spacy.io/usage/linguistic-features#named-entities), and [NLTK](https://www.nltk.org/book/ch07.html), among others.
  - Identify an approach that can automatically recognize entities and relationships using our data, possibly utilizing existing CNCF entities and their relationships.

- **Results**:

Our industry partner demands Named Entity Recognition (NER) on the gathered data hence we need to find suitable existing tools/approaches to achieve that.

## Findings

1. This article ([Custom Named Entity Recognition: A Solution for Unstructured Product Data](https://medium.com/@vkrntkmrsngh/custom-named-entity-recognition-a-solution-for-unstructured-product-data-aa2372eece04)) suggests using an existing LLM (preferably one that is trained on following instructions) with correct prompts. Models that should be analyzed/tested for this purpose include:
    - [GoLLIE](https://github.com/hitz-zentroa/GoLLIE): Model trained for Information Extraction [Apache-2.0 license]
    - [XLM-RoBERTa](https://huggingface.co/FacebookAI/xlm-roberta-base): Model trained on filtered CommonCrawl data containing 100 languages [MIT license]
    - [mDebertaV3](https://huggingface.co/microsoft/mdeberta-v3-base): Improved version of BERT and RoBERTa models [MIT license]
    - [UDOP](https://huggingface.co/microsoft/udop-large): Model designed for document image classification, document parsing, and document visual question answering [MIT license]
    - [mPLUG-DocOwl 1.5](https://github.com/X-PLUG/mPLUG-DocOwl): Model designed for document understanding [Apache-2.0 license]
2. Another option would be to use existing solutions, such as python packages Natural Language Toolkit (NLTK) ([NLTK](https://github.com/nltk/nltk)) [Apache-2.0 license] or SpaCy ([SpaCy](https://github.com/explosion/spaCy)) [MIT license] as described in these articles ([NER with NLTK and SpaCy](https://towardsdatascience.com/named-entity-recognition-with-nltk-and-spacy-8c4a7d88e7da), [NLP Entity Extraction NER Using Python NLTK](https://fouadroumieh.medium.com/nlp-entity-extraction-ner-using-python-nltk-68649e65e54b))

## Conclusion

There are several options that need to be tested to arrive at the best possible solution. As a first start, and if provided resources allow for it, using an LLM for the NER task seems promising and should be further investigated.


- **Link to Original Issue**: [Research and Select a Suitable NER Tool or Library Issue #44](https://github.com/orgs/amosproj/projects/57/views/2?pane=issue&itemId=63753030)
- **Original Assignee**: Daniel Schaeffer
