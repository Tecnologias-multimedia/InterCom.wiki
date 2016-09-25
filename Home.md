# Welcome to the intercom wiki!

## Sender algorithm (audio):

### Input:

1. <a href="https://www.codecogs.com/eqnedit.php?latex=P" target="_blank"><img src="https://latex.codecogs.com/png.latex?P" title="P" /></a> = number of bit-planes in the DWT domain.
2. <a href="https://www.codecogs.com/eqnedit.php?latex=D" target="_blank"><img src="https://latex.codecogs.com/png.latex?D" title="D" /></a> = number of DWT levels.
3. <a href="https://www.codecogs.com/eqnedit.php?latex=N" target="_blank"><img src="https://latex.codecogs.com/png.latex?N" title="N" /></a> = number of samples processed per iteration.

### Steps:

0. <a href="https://www.codecogs.com/eqnedit.php?latex=X&space;\leftarrow&space;P-1" target="_blank"><img src="https://latex.codecogs.com/png.latex?X&space;\leftarrow&space;P-1" title="X \leftarrow P-1" /></a>.
1. Capture <a href="https://www.codecogs.com/eqnedit.php?latex=N" target="_blank"><img src="https://latex.codecogs.com/png.latex?N" title="N" /></a> samples.
2. Compute the <a href="https://www.codecogs.com/eqnedit.php?latex=D" target="_blank"><img src="https://latex.codecogs.com/png.latex?D" title="D" /></a>-levels DWT of the array of samples. The DWT should be orthogonal.
3. Compress the samples (now represented by an array of DWT coefficients) using a bit-plane encoder. Supose <a href="https://www.codecogs.com/eqnedit.php?latex=P target="_blank"><img src="https://latex.codecogs.com/png.latex?P" title="P" /></a> planes. Generate a packet of code-stream for every plane of bits.
5. Send <a href="https://www.codecogs.com/eqnedit.php?latex=X&plus;1" target="_blank"><img src="https://latex.codecogs.com/png.latex?X&plus;1" title="X+1" /></a> packets.
6. Receive the number of packets <a href="https://www.codecogs.com/eqnedit.php?latex=X" target="_blank"><img src="https://latex.codecogs.com/png.latex?X" title="X" /></a> transmitted on time (before the maximum latency).
7. Go to step 1.

## Receiver algorithm (audio):

### Input:

1. <a href="https://www.codecogs.com/eqnedit.php?latex=P" target="_blank"><img src="https://latex.codecogs.com/png.latex?P" title="P" /></a> = number of bit-planes in the DWT domain.
2. <a href="https://www.codecogs.com/eqnedit.php?latex=D" target="_blank"><img src="https://latex.codecogs.com/png.latex?D" title="D" /></a> = number of DWT levels.
3. <a href="https://www.codecogs.com/eqnedit.php?latex=L" target="_blank"><img src="https://latex.codecogs.com/png.latex?L" title="L" /></a> = latency of the encoding system in seconds.
4. <a href="https://www.codecogs.com/eqnedit.php?latex=N" target="_blank"><img src="https://latex.codecogs.com/png.latex?N" title="N" /></a> = number of samples processed per iteration.

### Steps:

1. <a href="https://www.codecogs.com/eqnedit.php?latex=X&space;\leftarrow&space;0" target="_blank"><img src="https://latex.codecogs.com/png.latex?X&space;\leftarrow&space;0" title="X \leftarrow 0" /></a>.
2. while iteration_time < <a href="https://www.codecogs.com/eqnedit.php?latex=L" target="_blank"><img src="https://latex.codecogs.com/png.latex?L" title="L" /></a>:
    1. Receive a packet.
    2. <a href="https://www.codecogs.com/eqnedit.php?latex=X&space;\leftarrow&space;X&plus;1" target="_blank"><img src="https://latex.codecogs.com/png.latex?X&space;\leftarrow&space;X&plus;1" title="X \leftarrow X+1" /></a>.
    3. Progressively reconstruct the array of <a href="https://www.codecogs.com/eqnedit.php?latex=N" target="_blank"><img src="https://latex.codecogs.com/png.latex?N" title="N" /></a> DWT coefficients.
3. Send <a href="https://www.codecogs.com/eqnedit.php?latex=X" target="_blank"><img src="https://latex.codecogs.com/png.latex?X" title="X" /></a>.
4. Compute the <a href="https://www.codecogs.com/eqnedit.php?latex=D" target="_blank"><img src="https://latex.codecogs.com/png.latex?D" title="D" /></a>-levels inverse DWT.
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