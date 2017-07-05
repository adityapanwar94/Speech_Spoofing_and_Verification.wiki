# Speech Spoofing

The goal of this system if to convert the voice of one person to another person without altering the utterance.

## Workflow
![](https://github.com/eYSIP-2017/eYSIP-2017_Speech_Spoofing_and_Verification/blob/master/Speech_Spoofing/Workflow.png)

## Steps
1. [Data Collection](https://github.com/eYSIP-2017/eYSIP-2017_Speech_Spoofing_and_Verification/wiki/Data-Collection-for-Speech-Spoofing)
2. [Feature Extraction](https://github.com/eYSIP-2017/eYSIP-2017_Speech_Spoofing_and_Verification/wiki/Feature-Extraction-for-Speech-Spoofing)
3. [Mapping](https://github.com/eYSIP-2017/eYSIP-2017_Speech_Spoofing_and_Verification/wiki/Mapping-Function)
4. [Reconstruction](https://github.com/eYSIP-2017/eYSIP-2017_Speech_Spoofing_and_Verification/wiki/Reconstruction)

## Future Extensions
1. [PSOLA](https://en.wikipedia.org/wiki/PSOLA): This method can be used for reconstruction of speech signal effectively. It is supported in [Praat](http://www.fon.hum.uva.nl/praat/) Toolkit.
2. [STRAIGHT](http://www.wakayama-u.ac.jp/~kawahara/STRAIGHTadv/index_e.html): This is  non open source toolkit for feature extraction and speech reconstruction maintaining the quality of speech signal.
3. Other Neural Network Architectures like Sequence to Sequence Models with Attention Framework can be used to better model the mapping function between the source and target.
4. DTW: In case the available data set is not aligned in time, this can be done using [Dynamic Time Warping](https://en.wikipedia.org/wiki/Dynamic_time_warping). It can be implemented in Python using [librosa.core.dtw](https://librosa.github.io/librosa/generated/librosa.core.dtw.html)

## Applications
1. Synthetic Speech Production.
2. Entertainment Industry (Dubbing).

# Installations
1. [pyrenn](https://pyrenn.readthedocs.io/en/latest/)
2. [pysptk](http://pysptk.readthedocs.io/en/latest/)
3. [librosa](https://pypi.python.org/pypi/librosa)
4. [numpy](http://www.numpy.org)
5. [keras](https://keras.io)

# References
+ [Voice Conversion Implementation](https://github.com/Pooja-Donekal/Voice-Conversion)
+ [Overview](http://www.sciencedirect.com/science/article/pii/S0167639315300698)
+ [Voice Conversion using ANN](https://www.cs.cmu.edu/~awb/papers/icassp2009/2008_28.pdf)
+ [Voice Conversion using Deep RNN](https://github.com/albertaparicio/tfg-voice-conversion)
+ [Thesis on VC using Deep RNN](http://www.inesc-id.pt/pt/indicadores/Ficheiros/11103.pdf)