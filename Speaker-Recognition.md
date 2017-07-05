# Speaker Recognition
The built system could classify 10 voices with 100% accuracy tested on the ELSDSR dataset with 90 seconds of test speech per speaker.

## Workflow
![](https://github.com/eYSIP-2017/eYSIP-2017_Speech_Spoofing_and_Verification/blob/master/Speaker_Recognition/Workflow.png)

## Steps
1. [Data Collection](https://github.com/eYSIP-2017/eYSIP-2017_Speech_Spoofing_and_Verification/wiki/Data-Collection-for-Speaker-Recognition)
2. [Feature Extraction](https://github.com/eYSIP-2017/eYSIP-2017_Speech_Spoofing_and_Verification/wiki/Feature-Extraction-for-Speaker-Recognition)
3. [Model Building & Training](https://github.com/eYSIP-2017/eYSIP-2017_Speech_Spoofing_and_Verification/wiki/Training-Speaker-Recognition)
4. [Classification](https://github.com/eYSIP-2017/eYSIP-2017_Speech_Spoofing_and_Verification/wiki/Classifier-for-Speaker-Recognition)

## Future Extensions
1. Confusion Estimate.
2. Create a threshold to identify if the speaker is new.
3. User Interface to Train & Test using [Tkinter](https://docs.python.org/2/library/tkinter.html).
4. Testing with Real Life / Noisy Data.

## Applications
1. Attendance in Classrooms.
2. Voice Based Security in addition to Biometrics.

## Installations
1. NumPy: [numpy](https://www.scipy.org/scipylib/download.html)
2. Hidden Markov Models: [hmmlearn](https://pypi.python.org/pypi/hmmlearn)
3. Speech Signal Analysis: [librosa](https://pypi.python.org/pypi/librosa)

## References
+ [Text Independent Speaker Recognition using HMMs](http://www.wcsit.org/pub/2012/vol.2.no.6/Text-Independent%20Speaker%20Identification%20Using%20Hidden%20Markov%20Model.pdf)
+ [Speaker Recognition using GMM-HMM Hybrid Model](https://link.springer.com/content/pdf/10.1007%2FBFb0016000.pdf)
+ [Hidden Markov Models in Speech Applications by Rabiner](https://www.cs.ubc.ca/~murphyk/Bayes/rabiner.pdf)