This page contains information about the Noise Removal System made for the Speech Recognising System.
Spectral Subtraction Algorithm was used to remove noise.

STATUS : Works for certain SNRs.

IMPROVEMENT(S) : fft calculations are not very accurate in Python. MATLAB based coding might improve system response.

Concept:

It is based on the idea that an average estimate of noise from speech signal can be used to remove similar noise in the speech signal.

STEPS:
    1. Speech Input Partitioned into Frames / Buffers with a predefined amount of overlap.
    2. Initial Noisy Frames are Windowed, Transformed to Frequency Domain (FFT) and Averaged
    3. Each Frame is Windowed, Transformed to Frequency Domain (FFT) and Subtracted by Average Noise.
    4. Half Wave Rectification is performed
    5. Reconstruction through IFFT and Overlap-Add Method


Notes:
1. A brief period of silence (around 0.5 seconds) before speech makes the system better at removing noise.
2. We are mostly working in a noise free environment. So, it is important that the system works in a low SNR environment.

CHALLENGES:

1. Making it work at all SNRs
2. Deciding various parameters such as Frame Size, overlap that generalise well to all kinds of inputs.

ALTERNATIVE:
An alternative to Spectral Subtraction is LMS Adaptive Filtering.