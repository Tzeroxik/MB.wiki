# Index

1. [AutoEncoder](https://github.com/Tzeroxik/MB/wiki/AutoEncoders-API-documentation#constructor-AutoEncoder)

2. [train](https://github.com/Tzeroxik/MB/wiki/AutoEncoders-API-documentation#function-train) 

## constructor AutoEncoder

```Julia 
AutoEncoder(inout_dim::Int64, encoded_size::Int64)::AutoEncoder
```

Description: Creates an instance of ``AutoEncoder``

Arguments:

* inout_dim: dimension of the input/output layer.

* encoded_size: size of the encoded layer.

Returns: An Instance of AutoEncoder

## function train 

```Julia 
train(autoencoder::AutoEncoder, data::Array{Float,2}, nepochs::Int32)::Unit

# overload: default value for nepochs = 10
train(autoencoder::AutoEncoder, data::Array{Float,2})::Unit 
```

Description: Trains Autoencoder with provided dataset

Arguments:

* autoencoder: autoencoder object to train

* data: training dataset

* nepochs: number of epochs to train

Returns: Unit 