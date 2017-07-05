# Classification

Now, we have built models for every speaker in the data base. So, now we take our test examples and pass them through each model and obtain probabilities. We choose the speaker with highest Probability.

## Input

    test_speech1 = 'MREM_Sr8.wav'
    speech1, rate = librosa.core.load(test_speech1)
    feature_vectors1 = python_speech_features.mfcc(speech1, samplerate=rate)

## Computing Probabilities:
We run the following steps in a loop over all the speakers.
1. Load the pickle model using ]pickle.load](https://docs.python.org/2/library/pickle.html#pickle.load)
2. Use [score](http://hmmlearn.readthedocs.io/en/latest/api.html#hmmlearn.hmm.GMMHMM.score) method to find log probability of feature vectors obtained above.
3. Append them to a list called probability_vector

        probability_vector = np.empty(no_of_speakers)
        dictionary = dict()

        for i in range(no_of_speakers):
            model_filename = "gmodel"+str(i+1)  # Loading File Name
            sample = pickle.load(open(model_filename, "rb"))

            p1 = sample.model.score(feature_vectors1)

            probability_vector[i] = p1
            dictionary[sample.name] = p1

## Finding the best match:
Apply [numpy.argmax](https://docs.scipy.org/doc/numpy/reference/generated/numpy.argmax.html) to probability_vector. Using the index, load the corresponding pickle model and print the name.

    closest_match = np.argmax(probability_vector)
    closest_match_name = (pickle.load(open("gmodel" + str(closest_match + 1), "rb"))).name
    print(closest_match_name)

## Issues
Confusion Metric: Sometimes the log probabilities are too close that it is impossible to tell between 2 voices. So, this value was to be tuned so that confusions are reasonable.


