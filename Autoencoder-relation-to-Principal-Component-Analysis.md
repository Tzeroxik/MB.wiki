An Autoencoder is composed by two functions of an Autoencoder, the encoder (h = f(x)) and decoder (r = g(h))
can be compared to the Principal Component Analysis method for dimensional reduction.

The encoder function takes the original observations and learns new data representations with it's principal characteristics.  
A generic form of the PCA works as a Single Value Decomposition (SVD) of the 
dataset's the correlation matrix (or the normalized covariance matrix),
selecting the first k components (k being the new dimension of the principal component dataset)
and then multiplying those reduced factors.
This yields a reconstruction of the dataset containing only the principal components, 
these two techniques are similar in the sense that both output representations of
principal characteristics (or components) of the original dataset.    
    The decoder function is similar to performing multiplication of all 
the components of the factors of the SVD (not just the first k components),
reconstructing an approximation of the original observations.
    This has the advantage of where the PCA of the first k principal components can only
yield lower dimension reconstructions of the original dataset, a decoder can  
produce new data that fits the original dataset's characteristics and dimension.











