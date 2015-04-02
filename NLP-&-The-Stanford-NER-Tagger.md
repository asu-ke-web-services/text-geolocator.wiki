# NLP & The Stanford NER Tagger

## Python NLTK

Python has a well-developed module for natural language processing called the [Natural Language Toolkit (NLTK)](http://www.nltk.org/). This application makes use of a specific sub-module within the NLTK for our language processing needs called the Stanford NER Tagger.

## Stanford NER Tagger

The [Stanford NER Tagger](http://nlp.stanford.edu/software/CRF-NER.shtml) is a Named Entity Recognizer. It comes equipped with several trained models. Using these models, the Tagger is quite accurate at identifying named entities in text such as People and Locations.  

The NER Tagger is written in Java, but it has been ported to Python. Click [here](http://textminingonline.com/how-to-use-stanford-named-entity-recognizer-ner-in-python-nltk-and-other-programming-languages) for a tutorial on how to set up the Tagger in Python with NLTK.

## How We Use It

Refer to the developer's guide for specific information on how the NLTK and Stanford NER Tagger are utilized in the code.

On a high level, the application flow looks like this:
    
    1. The user's text file is uploaded to the server
    2. The server strips all text from the file
    3. The server removes all '.', '!', and '?' marks from the text
    4. The server submits the text to the Stanford NER Tagger for tagging
    5. The output of the Stanford NER Tagger is trimmed to only include tagged "Locations"
    6. The server removes all duplicates from the Tagger's output
    7. The server gives the distinct list of locations to the Geolocator

## Special Notes

The Stanford NER Tagger does not like punctuation marks. Specifically, '.', '!', and '?'. So, before processing a user's submitted text, all of those punctuation marks are replaced with a single space.

The NLTK is a very large Python module. It is possible that, to reduce build time, only the parts relevant to the Stanford NER Tagger could be installed instead of the whole module.