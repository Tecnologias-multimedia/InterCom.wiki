# Welcome to the intercom wiki!

## Sender algorithm (audio):

### Input:

1. P = number of bit-planes in the DWT domain.
2. D = number of DWT levels.
3. N = number of samples processed per iteration.

### Steps:

0. X <- P-1.
1. Capture N samples.
2. Compute the D-levels DWT of the array of samples. The DWT should be orthogonal.
3. Compress the samples (now represented by an array of DWT coefficients) using a bit-plane encoder. Supose P planes. Generate a packet of code-stream for every plane of bits.
5. Send X+1 packets.
6. Receive the number of packets X transmitted on time (before the maximum latency).
7. Go to step 1.

## Receiver algorithm (audio):

### Input:

1. P = number of bit-planes in the DWT domain.
2. D = number of DWT levels.
3. L = latency of the encoding system in seconds.
4. N = number of samples processed per iteration.

### Steps:

1. X <- 0.
2. while iteration_time < L:
    2.1. Receive a packet.
    2.2. X <- X+1.
    2.3. Progressively reconstruct the array of N DWT coefficients.
3. Send X.
4. Compute the D-levels inverse DWT.
5. Play the array of samples.
6. Go to step 1.

## Some useful links:

1. [Audio Compression using Wavelet Techniques](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.726.2943&rep=rep1&type=pdf).
2. [High-Quality  Audio  Compression Using  an  Adaptive  Wavelet  Packet Decomposition and Psychoacoustic Modeling](http://profesores.elo.utfsm.cl/~mzanartu/IPD414/Docs/Srinivasan%20and%20Jamieson.pdf).
3. [PyWavelets - Discrete Wavelet Transform in Python](http://www.pybytes.com/pywavelets/).
4. [Novel Image Compression Using Bit Plane Slicing](https://spin.atomicobject.com/2013/10/08/image-compression-bit-planes/).
5. [Text coding](http://www.ual.es/~vruiz/Docencia/Apuntes/Coding/Text/index.html).
6. [Audio Coding Fundamentals](http://www.ual.es/~vruiz/Docencia/Apuntes/Coding/Audio/00-Fundamentals/index.html).
7. [Compresión Lossy de Imágenes en el Dominio Wavelet](http://www.ual.es/~vruiz/Docencia/Apuntes/Coding/Image/Image-Compression-Lab/index.html).
8. [Wavelet Filter Banks in Perceptual Audio Coding](http://etd.uwaterloo.ca/etd/scplee2003.pdf).
9. [A Scalable and Progressive Audio Codec](http://isdl.ee.washington.edu/projects/audiocodec/vintonatlasicassp2001.pdf).
10. [Progressive Audio Coding](https://sites.google.com/site/sviridov86/).