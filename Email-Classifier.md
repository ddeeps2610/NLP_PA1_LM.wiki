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
Random sentences are generated from each of these above trained models. This was done to see which of the N-gram models generate a meaningful sentences. To generated the random sentence, a random word was selected that contained the start flag(\<s\>) as the current state. For Unigram, the second unigram was selected randomly. Then for each current state, the next highest probable N-gram was selected from the model and appended to the random sentence. The current state is then assigned to the new N-gram thus selected. The process is continued until the stop Flag(</s>). Some of the random sentences generated from each model is mentioned below.

### Random sentences for Unigram model for UPTRAIN corpus:
> \<s\> and any RSVP BY again and location these to any RadishesBroccoli the 25 Nancy As \</s\>  
> \<s\> -1 it the the will that of been feeling was looking Louise if Officer payback summary I considered that contact more ID complications oil Frankie a inthe 1:00 used for with former the will it Tom She 25190 \</s\>  
> \<s\> Public to is target enter to \</s\>  

### Random sentences for Bigram model for UPTRAIN corpus:
> \<s\> Please call will appear with Northern Natural Gas Control713-853-5660 \</s\>  
> \<s\> Ibelieve that cookie dough please give me as speculates on all thecode related matters \</s\>  
> \<s\> Gavin discussed tomorrow only cycle to the number 877-540-9892International dial-in information contained in your PERMANENT ACCESS of the committee via e mail he be change -RRB- Number 1-800-283-1805Thanks ! \</s\>  

### Random sentences for Trigram model for UPTRAIN corpus:
> \<s\> Review the trends discovered from the team Doug Wood -LRB- Continental Gas -RRB- Peter Styles -LRB- EU and Continental Europe in addition to his current UK responibilities \</s\>
> \<s\> Please let me know before COB Thursday so I can start putting it together.Thanks Rod Hayslett12/13/2000 06:52 AM \</s\>
> \<s\> Attached is a large margin even if we can get an Enron T-shirt and Enron except for the week of March - These volumes should be monitored closely to make sure that you have any questions regarding this breakout please let me know \</s\>

### Random sentences for Unigram model for DOWNTRAIN corpus:
> \<s\> Open Venetian Daily employee We hours 713 646 2308 do questions \</s\>
> \<s\> recommendation the 28 the the We from When the will had being \</s\>
> \<s\> Trailing a keep effort this of increase If before related company a LaSalle companies 30 the for ofhandling Life to \</s\>

### Random sentences for Bigram model for DOWNTRAIN corpus:
> \<s\> Northern Border crossing now \</s\>
> \<s\> You hear you can give them in compliance \</s\>
> \<s\> getting much money does your information is not relying upon it was covered extensively.RegardsDelainey ---------------------- \</s\>


### Random sentences for Trigram model for DOWNTRAIN corpus:
> \<s\> Delay for trucks at BC truck crossing now up to you today.Steve I will take the week of November this tenor will be located next to Gas.Scott and Hunter ----- \</s\>  
> \<s\> Please advise as to what we have recently closed 3 deals with third party to the Interim here 's the info \</s\>  
> \<s\> In this important legislation \</s\>  

From these above examples, we could conclude that Trigram models were better in generating random, yet, meaningful sentences. In general, the higher the order of N-grams, the better the models in generating meaningful sentences.

