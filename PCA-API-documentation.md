# Index

1. [count_principal_components](https://github.com/Tzeroxik/MB/wiki/PCA-API-documentation#function-count_principal_components)

2. [principal_components](https://github.com/Tzeroxik/MB/wiki/PCA-API-documentation#function-principal_components) 

3. [reduce_dimensionality](https://github.com/Tzeroxik/MB/wiki/PCA-API-documentation#function-reduce_dimensionality)

4. [pca](https://github.com/Tzeroxik/MB/wiki/PCA-API-documentation#function-pca)

5. [correlation_matrix](https://github.com/Tzeroxik/MB/wiki/PCA-API-documentation#function-correlation_matrix)

## function count_principal_components

```Julia 
count_principal_components(dataset_pca::SVD)::UInt32 
```

Description: Counts how many columns of the unitary matrix have a norm > 1.

Arguments:

* dataset_pca: the SVD representing the principal component factorization of the dataset matrix (see ``pca`` function).

Returns: the number of components to be selected on dimensional reduction.

## function principal_components

```Julia  
principal_components(dataset_pca::SVD, k::UInt32)
```

Description: Calculates a principal component matrix, 
if one wants to reduce the dimension of the original data. 
This function is used as an internal or if one wants to observe Principal components (to perform dimension reduction see ``reduce_dimensionality``).

Arguments:

* dataset_pca: the SVD representing the principal component factorization of the dataset matrix (see ``pca`` function).

* k a positive integer.
 
Returns: the principal component Matrix (S * diagonal(U)) of type (Array{Float64, 2}).

## function reduce_dimensionality

```Julia 
reduce_dimensionality(dataset_pca::SVD, k::Int32 = 0)::Array{Float64,2}  
```

Description: Calculate the lower dimension dataset matrix. if k = 0 (or one isn't provided) 
calculates the number of components select on the PCA
is determined by calling the function ``count_principal_components``.

Arguments:

* dataset_pca: the SVD representing the principal component factorization of the dataset matrix (see ``pca`` function).

* k: a non-negative integer (Optional argument).

Returns: The lesser dimension data reconstruction matrix (Array{Float64,2}).

## function pca

```Julia 
pca(mat::Array{Float64 ,2})::SVD
```
Description: calculates the principal components matrix of a dataset.

Args: 

* mat: A matrix (Array{Float64,2}) containing labels as columns and observations as rows. 

Returns: A Julia SVD object containing the decomposition of the correlation matrix.

## function correlation_matrix

```Julia 
correlation_matrix(mat::Array{Float64 ,2})::Array{Float64 ,2}    
```
Description: calculates the principal components matrix of a dataset.

Args: 

* mat: A matrix (Array{Float64,2}) containing labels as columns and observations as rows. 

Returns: The covariance matrix (Array{Float64,2}) with the same dimension of ``mat``.