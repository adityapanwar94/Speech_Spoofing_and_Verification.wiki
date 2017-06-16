This page contains information about the Noise Removal System made for the Speech Recognising System.
Spectral Subtraction Algorithm was used to remove noise.

STATUS : Works for certain SNRs.

IMPROVEMENT(S) : fft calculations are not very accurate in Python. MATLAB based coding might improve system response.

Concept:

It is based on the idea that an average estimate of noise from speech signal can be used to remove similar noise in the speech signal.

STEPS:
    1. Band Pass Filtering.
    2. Speech Input Partitioned into Frames / Buffers with a predefined amount of overlap.
    3. Initial Noisy Frames are Windowed, Transformed to Frequency Domain (FFT) and Averaged
    4. Each Frame is Windowed, Transformed to Frequency Domain (FFT) and Subtracted by Average Noise.
    5. Half Wave Rectification is performed.
    6. Reconstruction through IFFT and Overlap-Add Method.

Notes:
1. A brief period of silence (around 0.5 seconds) before speech makes the system better at removing noise.
2. We are mostly working in a noise free environment. So, it is important that the system works in a relatively higher SNR environment.
3. Band Pass Filter basically removes all frequencies that are not contained in the frequency range. This was implemented in Python using SciPy and NumPy functions. We can use different windows for the Band Pass Filtering. (Kaiser, Hann etc...)

CHALLENGES:

1. Making it work at all SNRs
2. Deciding various parameters such as Frame Size, overlap that generalise well to all kinds of inputs.

ALTERNATIVE:
An alternative to Spectral Subtraction is LMS Adaptive Filtering.