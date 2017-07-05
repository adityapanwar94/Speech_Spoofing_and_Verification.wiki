# Training
In training, models are built and data is fed to them, so that they learn certain parameters. In our project, models were built using GMMs and HMMs. 

## Model Building
We use HMM with Gaussian Mixture Emissions to model Speaker related information. One model is built for every speaker in the dataset. This can be done using [GMMHMM](http://hmmlearn.readthedocs.io/en/latest/api.html#gmmhmm) class of hmmlearn package.

### Parameters
1. Number of States : We chose 3. The number is advised to be between 3 and 10 in [this paper](https://www.cs.ubc.ca/%7Emurphyk/Bayes/rabiner.pdf). Each state models certain speaker parameters.
2. Number of Mixtures : We chose 128. Recommended between 32 and 512 in [this paper](https://link.springer.com/content/pdf/10.1007%2FBFb0016000.pdf).
3. Covariance Type : Diagonal. Most used in Speaker Recognition.
4. Initial Parameters : Used Default. It is sometimes better to use pre initialised values for **pi** and **a** in order to make a left-to-right model which models speech signals better. We can use [score](http://hmmlearn.readthedocs.io/en/latest/api.html#hmmlearn.hmm.GMMHMM.score) method to check which gives better results.

### Implementation

#### Initial Parameters
    n = 3  # Number of States of HMM.
    Mixtures = 128  # Number of Gaussian Mixtures.

#### Using Randomly Initialised Parameters:

    model = GMMHMM(n_components=N, n_mix=Mixtures, covariance_type='diag')

#### To force a left to right model:

    startprob = np.ones(N) * (10**(-30))  # Left to Right Model
    startprob[0] = 1.0 - (N-1)*(10**(-30))
    transmat = np.zeros([N, N])  # Initial Transmat for Left to Right Model
    for i in range(N):
        for j in range(N):
            transmat[i, j] = 1/(N-i)
    transmat = np.triu(transmat, k=0)
    transmat[transmat == 0] = (10**(-30))
    model = GMMHMM(n_components=N, n_mix=Mixtures, covariance_type='diag', init_params="mcw")
    model.startprob_ = startprob
    model.transmat_ = transmat

## Fitting
A HMM is characterised by 3 parameters : 
* Start Probability (pi), 
* Transition Probability Matrix (a) 
* Emission Matrix (b). 
These parameters are learnt using Forward Backward Algorithm. The [fit](http://hmmlearn.readthedocs.io/en/latest/api.html#hmmlearn.hmm.GMMHMM.fit) method does the job for us. It takes as arguments, the training feature vectors. It is also possible to input Multiple Observation Sequences. If that is the case, we also have to pass the lengths array that was created earlier.

### Implementation

#### Concatenating all input features
    model.fit(feature_vectors)

#### Giving every input file separately (Multiple Observation Sequences)
    model.fit(feature_vectors, lengths)

## Storing
Once Model parameters are learned, we have to store them. We also need a name string for every speaker. So, we created a separate class called GMMModel() whose objects are the model and a name. Then we use [pickle.dump](https://docs.python.org/2/library/pickle.html#pickle.dump) to store the model, so that it can be loaded when classification needs to be done.

### Implementation

#### User Defined Class

    class GMMModel(object):  # CLASS FOR HMM WITH GAUSSIAN MIXTURE EMISSIONS

        def __init__(self, model_name, name):
            self.model = model_name  # Object of Type GMMHMM from hmmlearn
            self.name = name  # Name of Speaker

#### Creating a Binary File

    speaker_number = 12 # What is the speaker's number
    model_filename = "gmodel"+str(speaker_number)
    f = open(model_filename, "wb")

#### Pickling
    sample = GMMModel(model, "MREM")  # TODO: Change Name as well.
    pickle.dump(sample, f)
