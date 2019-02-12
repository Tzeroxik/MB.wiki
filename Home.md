Welcome to the MB wiki!

This package works with Julia 1.0.3 compatible toolchain.

**A version geompack (by the Curricular Unit's teacher [Gonçalo Morais, Phd](http://gnupost.com/gmorais/)) updated to 1.0.3 is used for demonstration purposes on the Ijulia notebooks.**

## Index

* [API Documentation](https://github.com/Tzeroxik/MB/wiki/Package-Documentation)

* [Autoencoder relation to Principal Component Analysis](https://github.com/Tzeroxik/MB/wiki/Autoencoder-relation-to-Principal-Component-Analysis)

## Examples 

Examples for this project are toy models located in [jupyter notebooks](https://github.com/Tzeroxik/MB/tree/master/jupyter-notebooks)

# PCA toy model (denoizing a cosine signal)

The first example is a toy model with a 3-dimensional cosine signal, each dimension filtered through a linear function 
which can be expressed by the vector (0.3x, 0.5y, 0.2z) with random (x,y,z).

Afterwards we use PCA to find the component with highest variance, that component being the first principal component (that component being the an approximation of the cosine function).

# AutoEncoder toy model (denoising MNIST)

The autoencoder toy model is done by training an autoencoder instance with noisy (28x28 dimension) MNIST images,
and a 32 encoder size, then reproducing denoised versions of other MNIST images.

### Results with better resolution (original clean examples / Denoized reconstructions)

<img src="https://i.imgur.com/ONkDHPj.png"><img/>

* trained for 10 epochs

<img src="https://i.imgur.com/GCgYPa1.png"><img/>

* trained for 20 epochs
