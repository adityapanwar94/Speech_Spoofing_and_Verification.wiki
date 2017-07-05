# Reconstruction

To reconstruct speech signal from MCEP features, we just back track the way it was produced. So, we use [pysptk.mgc2sp](http://pysptk.readthedocs.io/en/latest/generated/pysptk.conversion.mc2sp.html#pysptk.conversion.mc2sp) function to regenerate a log spectrum. We then apply exponent to get a FFT domain representation of output signal. Finally, we apply Inverse Short Time Fourier Transform to obtain Time Domain Speech Signal. We use the [librosa.core.istft](https://librosa.github.io/librosa/generated/librosa.core.istft.html) function to do this job.

## Implementation

    # Pre Processing the mac vectors.
    mgc = mgc.copy(order="C")
    # Finding Log Spectrum.
    logspec = np.apply_along_axis(pysptk.mgc2sp, 1, mgc, 0.41, 0.0, frameLength)
    # Convert to FFT Domain.
    spec = np.exp(logspec).T
    # Convert to Time Domain.
    output_speechover = librosa.core.istft(spec, hop_length, frameLength, pysptk.blackman(frameLength))

## MLSA Filter

For the sake of reconstruction, an MLSA Filter of order 24 was implemented using the SPTK Command mlsadf. For using this, we extract fundamental frequency of speaker using pitch Command. This is then excited using excite command this is passed through MLSA Filter with MCEP used as Filter Coefficients.

For implementing this, please follow the [link](http://downloads.sourceforge.net/sp-tk/SPTKexamples-3.10.pdf) and go to Voice Conversion Sub Section.

## Other Approaches

### STRAIGHT
STRAIGHT is a tool for manipulating voice quality, timbre, pitch, speed and other attributes flexibly. It is an always evolving system for attaining better sound quality, that is close to the original natural speech, by introducing advanced signal processing algorithms and findings in computational aspects of auditory processing. 
STRAIGHT decomposes sounds into source information and resonator (filter) information. This conceptually simple decomposition makes it easy to conduct experiments on speech perception using STRAIGHT, the initial design objective of this tool, and to interpret experimental results in terms of huge body of classical studies.
For More Info, go [here](http://www.wakayama-u.ac.jp/~kawahara/STRAIGHTadv/index_e.html)

### PSOLA
It can be used to modify the pitch and duration of a speech signal. PSOLA works by dividing the speech waveform in small overlapping segments. To change the pitch of the signal, the segments are moved further apart (to decrease the pitch) or closer together (to increase the pitch). To change the duration of the signal, the segments are then repeated multiple times (to increase the duration) or some are eliminated (to decrease the duration). The segments are then combined using the overlap add technique. PSOLA can be used to change the prosody of a speech signal.
PSOLA can be done using [Praat Overlap Add](http://www.fon.hum.uva.nl/praat/manual/overlap-add.html)

## Issues
Our methods used for reconstruction were barely satisfactory. This is because of not having access to tools such as STRAIGHT or PSOLA. So, the reconstructed signal either lost Pitch Information or became noisy.