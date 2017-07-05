Welcome to the eYSIP-2017_Speech_Spoofing_and_Verification wiki!

22/5/17

Allotment of Projects

23/5/17

Meeting with mentors. Goals Discussed. 
Basic Readings Started.

Links : 

https://pdfs.semanticscholar.org/b543/bebfc1e6f6985193eafc9d7e74dbee08253e.pdf
http://www.cs.ubc.ca/~murphyk/Bayes/rabiner.pdf
http://accentsjournals.org/PaperDirectory/Journal/IJACR/2012/12/23.pdf

24/5/17

Document created after a literature survey.
Low Pass filter designed and Python Scipy, Numpy & Matplotlib functions familiarised.

25/5/17

Readings on Spectral Subtraction Method.
Band Pass Filter for Speech Signals designed and Uploaded to GitHub.

Links:

http://file.scirp.org/pdf/JSIP_2014051615300944.pdf
http://mirlab.org/jang/books/audioSignalProcessing/

26/5/17

Implementation of Spectral Subtraction method.
All errors were corrected. Some tuning was made to adapt it to specific SNRs

27/5/17

Survey to select best feature extraction method.
Learning About MFCC Method of Feature Extraction.
Improving the Noise Removal System.

Links:

http://www2.cmpe.boun.edu.tr/courses/cmpe362/spring2014/files/projects/MFCC%20Feature%20Extraction.pdf
https://librosa.github.io/librosa/generated/librosa.feature.mfcc.html#librosa.feature.mfcc
http://haythamfayek.com/2016/04/21/speech-processing-for-machine-learning.html

29/5/17

Started readings on Hidden Markov Models.
Wrote a small program that gets the feature vectors, given an audio file using librosa package.

Started looking into LSTM recurrent neural networks which has to be used for speech to text.

Links:

http://www.wcsit.org/pub/2012/vol.2.no.6/Text-
Independent%20Speaker%20Identification%20Using%20Hidden%20Markov%20Model.pdf
http://www.dtic.mil/dtic/tr/fulltext/u2/a320696.pdf
http://www.cs.cmu.edu/~roni/10601-slides/hmm-for-asr-whw.pdf
https://librosa.github.io
http://andrew.gibiansky.com/blog/machine-learning/speech-recognition-neural-networks/

30/5/17

Readings on HMM Algorithms & Implementations
1. Forward - Backward Algorithm
2. Baum - Welch Algorithm.

Looked into the implementation methods of LSTM in python(pybrain/keras).
New library for mfcc feature extraction found(python_speech_features)

Links:

https://en.wikipedia.org/wiki/Baum–Welch_algorithm
http://www.dtic.mil/dtic/tr/fulltext/u2/a320696.pdf
http://www.ijeit.com/Vol%203/Issue%201/IJEIT1412201307_16.pdf
https://www.cse.iitb.ac.in/~nirav06/i/HMM_Report.pdf
https://en.wikipedia.org/wiki/Forward–backward_algorithm
https://www.youtube.com/watch?v=9yl4XGp5OEg
https://en.wikipedia.org/wiki/Expectation-maximization_algorithm
https://www.youtube.com/watch?v=AnbiNaVp3eQ
https://stackoverflow.com/questions/25967922/pybrain-time-series-prediction-using-lstm-recurrent-nets
https://github.com/jameslyons/python_speech_features

31/5/17

Started implementation of HMM Algorithms.
Currently Making Forward Algorithm to compute Probability of Observation given a trained model.

Challenges :

Scaling of forward parameter alpha, which will become numerically insignificant when observation is long.

1/6/17

Formulated Problem statement clearly. Understood Vector Quantisation and Classification, given a model.
Made a simple Workflow chart.

Challenges:

Understanding the difference between Vector Quantisation and Clustering.
Implementing the Mathematical Structure of a Hidden Markov Model in Python and maintaining consistency.

2/6/17

Understood the Working of K-Means algorithm and tested it on various data sets. Currently using the K-Means class from scikit-learn package. LBG method is also considered to implement clustering.
Organised the coding a little bit. Created separate classes and Python files for various parts of the program.
Implemented the Classification Program using Forward Algorithm and Vector Quantisation.

3/6/17
Started Work on Training Algorithms. Experimenting with various methods including
1. Forward Backward
2. hmmlearn Package

5/6/17
Continued work on Forward Backward Algorithm. Implemented Scaling and Improved Modularity of overall code.
Working on Interfacing Training and Classifier Programs.

Started learning about tensorflow.

https://www.tensorflow.org/get_started/

6/6/17
Project Presentations...

7/6/17
Going through some sample LSTM and CTC code(reference) on tensorflow.
https://github.com/igormq/ctc_tensorflow_example/blob/master/ctc_tensorflow_example.py

8/6/17 - 10/6/17
Worked on HMM Training.
Obtained ELSDSR Dataset for Speaker Identification.
Trying to use hmmlearn library. If it doesn't work, have to use HMM Forward Backward Implementation.
Obtained a little improvement on training and testing.
Obtaining new data sets.
Found a few bugs in the code. Found out how to tune a few parameters like Number of States, Number of Clusters etc...

12/6/17 - 13/6/17
Trained HMM for 3 speakers and obtained close to 100% accuracy. Number of States = 8 and Number of Clusters = 1024.
Trying to obtain more data so that the probability margins are not very close.
Looking at other options like GMMs to improve performance.

14/6/17
Incorporated Gaussian Mixture Models to the existing HMM framework. Results improved drastically with 100% identification for 10 speakers. Models have been built for 10 speakers (5 Female and 5 Male).

15/6/17
Minor improvements and changes to the GMM-HMM Code. On ELSDSR Dataset, the parameters used were:
Number of states of HMM -> 3
Number of Gaussian Mixtures per state -> 128
Training Data -> approx. 100 seconds per person.
Library used -> hmmlearn.
Wrote descriptions and comments to code and uploaded to GitHub.

16/6/17 - 17/6/17
Started Literature Survey on Speech Spoofing. 
Reading on Voice Conversion (VC) Systems and Text-to-Speech (TTS) Systems.
Deciding on the methods: ANNs or GMMs or DNNs.

Links:
https://www.cs.cmu.edu/~awb/papers/icassp2009/2008_28.pdf
https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/44312.pdf
http://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=6495700

19/6/17
Started the basic ground work for the Python Program.
Debugging Multiple Layers in Speech to text Conversion

20/6/17
Learning about SPTK Toolkit, TensorFlow and LSTM-RNNs

21/6/17
Started Implementing the Speech Spoofing Training Program.
Researching on various implementation options for feature extraction, DTW and NNs

22/6/17
Feature Extraction for Spoofing.
Found more material on Voice Conversion.

23/6/17 - 24/6/17
Started work on Neural Network for Mapping MCEP Features
Working on MLSA Filter from SPTK Toolkit.

26/6/17 - 27/6/17
MLSA Filter did not work as expected. Produces noise.
Built a primitive speech reconstructor by back tracking the procedure used to obtain features. The synthesised speech sounds robotic.
Started implementing Keras Neural Network.
Made Poster.
Started work on Tutorial & Documentation.

28/6/17 - 29/6/17
Made Voice Conversion Program using pyrenn.
Debugged VC System.

30/6/17
Project Demonstration.

1/7/17 - 6/7/17
Tutorials, Documentation & Report Making.

7/7/17
End of Internship.