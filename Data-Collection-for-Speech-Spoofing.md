# Data Collection
For the purpose of Speech Spoofing (a.k.a Voice Conversion), we require data that where the utterance by source and target is the same. Preferably, it must be aligned in time as well. Not many datasets are available if time alignment is a must. We used arctic database and VCTK-Corpus can also be used.

## Creating Source Data & Target Data for Training

Once dataset is obtained, we need a way to incorporate it into our project. Requirement is that all the data has to be manually concatenated into a single .wav file before applying them to the training process.
This can be done with the help of [Audacity](http://www.audacityteam.org) or any other concatenation tool.

## Reading .wav file
Once data is loaded into the program, we have to convert it to numbers. This can be done using [librosa.core.load](https://librosa.github.io/librosa/generated/librosa.core.load.html#librosa.core.load). It returns the Speech in Digital Format and the Sampling Rate. An example is illustrated below.

    file_name = "source_train.wav"
    speech, rate = librosa.core.load(file_name)

## Time Alignment of Data
If input data is not aligned in time, we need to perform [Dynamic Time Warping](https://librosa.github.io/librosa/generated/librosa.core.dtw.html#librosa.core.dtw).

## Issues
1. How much Training Data ?: This was something that was experimented a lot with. After multiple checks, we had only used around 50 utterances to train the initial model.
2. Concatenating Data using librosa did not work as expected.
3. 