# Data Collection

## Datasets

Download any of the following data sets to work. We used ELSDSR Dataset for our project.
1. [ELSDSR](http://www2.imm.dtu.dk/~lfen/elsdsr/index.php?page=avl)
2. [VCTK-Corpus](http://datashare.is.ed.ac.uk/handle/10283/2119?show=full)
3. [CHAINS](http://chains.ucd.ie/ftpaccess.php)
4. [CMU Database](http://www.speech.cs.cmu.edu/databases/)

## Accessing Dataset
Now that the data is downloaded, we need a way to read them into our project. This is done by the function
[os.listdir](https://www.tutorialspoint.com/python/os_listdir.htm).

    file_path = "/Users/..."  # Enter your file path
    file_names = os.listdir(file_path)

We can also manually create a list of the file names if training data is less.

    file_names = ["MREM_Sa.wav", "MREM_Sb.wav", "MREM_Sc.wav", "MREM_Sd.wav", "MREM_Se.wav", "MREM_Sf.wav",     "MREM_Sg.wav"]

## Reading .wav file
Once data is loaded into the program, we have to convert it to numbers. This can be done using [librosa.core.load](https://librosa.github.io/librosa/generated/librosa.core.load.html#librosa.core.load). It returns the Speech in Digital Format and the Sampling Rate. An example is illustrated below.

    speech, rate = librosa.core.load(file_names[0])

## Issues
1. How much Training Data ?: This was something that was experimented a lot with. Finally 90 seconds was taken. But maybe even lesser data could have worked. It is a trade off between number of speakers and training data for each speaker. For our training set of 10 speakers and out goal of 100% accuracy, 90 to 100 seconds of training data was ideal.




