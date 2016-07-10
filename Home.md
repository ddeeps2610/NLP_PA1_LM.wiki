Welcome to the Email Classifier wiki!

This project implements an email classifier to determine if the email is sent from junior to senior or the other way round! This task is implemented using Language models and the implementation details are explained below.

# Input dataset:
There are 3 input files, one each for training, validation and testing. The training and validation input files contain a set of emails in the following format:  
UPSPEAK/DOWNSPEAK  
\*\*START\*\*  
(email content)  
\*\*EOM\*\* 

The UPSEAK label indicates that the email is sent from junior to senior and the lable DOWNSPEAK indicates that the email is sent from senior to junior employee.

The test dataset lacks the UPSPEAK/DOWNSPEAK labels since they are meant for final testing.

# Preprocessing:
Using a standard corpus often requires preprocessing of the data to ﬁt the task at hand. In this section, the datasets are processed to generated corpus for different labels. First, the emails are segregated into UPSPEAK emails and DOWNSPEAK emails as per their lables. Once all emails from same label are aggregated, email bodies are extracted and tokenized into sentences. Then the start(\<s\>) and stop(<\s>) flags are inserted for each sentence. Set of all these sentences from same label forms the corpus for that label. Thus, training dataset creates the uptrain and downtrain corpus for training the model. The validation dataset creates the up validation and down validation corpus for validating the trained model. Finally, since the test dataset doesn't contain any labels, all emails are extracted from the test dataset and are processed to generate the updown test corpus for testing the model. 

# Modeling:
## Training the Model:
Unigram, Bigram and Trigram models are developed and trained on uptrain and downtrain datasets separately. Thus we generate the unigram, bigram and trigram uptrain models and similar language models for downtrain. To generate these models, first we count the occurrences of each N-grams and then compute their conditional probabilities. While generating the N-grams, the case sensitivity was ignored, thus 'the' and 'The' are counted as same N-gram.

## Random sentence generation:
Random sentences are generated from each of these above trained models. This was done to see which of the N-gram models generate a meaningful sentences. To generated the random sentence, a random word was selected that contained the start flag(\<s\>) as the current state. For Unigram, the second unigram was selected randomly. Then for each current state, the next highest probable N-gram was selected from the model and appended to the random sentence. The current state is then assigned to the new N-gram thus selected. The process is continued until the stop Flag(</s>). From these random sentences thus generated, we could conclude that Trigram models were better in generating random, yet, meaningful sentences. In general, the higher the order of N-grams, the better the models in generating meaningful sentences.

