# Index

1. [count_principal_components](https://github.com/Tzeroxik/MB/wiki/AutoEncoders-API-documentation#constructor-AutoEncoder)

2. [principal_components](https://github.com/Tzeroxik/MB/wiki/AutoEncoders-API-documentation#function-train) 

## constructor AutoEncoder

```Julia 
function AutoEncoder(inout_dim::Int64, encoded_size::Int64)::AutoEncoder
```

Description: Creates an instance of ``AutoEncoder``

Arguments:

* inout_dim: dimension of the input/output layer.

* encoded_size: size of the encoded layer.

Returns: An Instance of AutoEncoder

## function train 

```Julia 
function train(autoencoder::AutoEncoder, data::Array{Float,2})::Unit 
```

Description: Trains Autoencoder with provided dataset

Arguments:

* autoencoder: autoencoder object to train

* data: training dataset

Returns: Unit 