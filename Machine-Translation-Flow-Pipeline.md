Welcome to the MTEnglish2Odia wiki!
# Machine Translation Flow Pipeline
## Objective
This document explains to various pipeline flows for training and querying of English to Odia the translation.
I have tried to explain the concepts as low level as possible for an amateur technical person.
## Important Terms and their meaning
Terms               | Meaning
:-------------------|:--------------------------------|
Parallel pairs      |
Corpus              |
Machine Learning    |
Translation         |
Transliteration     |
Machine Translation |
Phrase              |
Neural Machine Translation |
Agent               |
Crawler             |
Domain              | Business level like Healthcare, IT, Tourism, Religious text, etc.
POS tags            | Part of speech tags like Noun, Verb etc.
NER                 | Named Entity Recognition like Person, Organization, Place, etc.

## Ingestion
Inserting parallel pairs to create the Machine Learning model. You can checkout the following diagram for the entire flow of the Ingestion pipeline.

![Ingestion Pipeline](./img/Ingestion_pipeline.png)