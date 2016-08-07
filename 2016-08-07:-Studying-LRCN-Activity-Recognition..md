References:

Project source: https://people.eecs.berkeley.edu/~lisa_anne/LRCN_video

#Network Infrastructure

| Input Layer      |       samples      |   clip_markers    |   labels
| ---------------- |--------------------|-------------------|--------------------
|                  | Convolution        |                   |                   |
|                  | ReLu               |                   |                   |
|                  | Pooling            |                   |                   |
|                  | LRN                |                   |                   |
|                  | Convolution        |                   |                   |
|                  | ReLu               |                   |                   |
|                  | Pooling            |                   |                   |
|                  | LRN                |                   |                   |
|                  | Convolution        |     Reshape       |      Reshape      |
|                  | ReLu               |                   |                   |
|                  | Convolution        |                   |                   |
|                  | ReLu               |                   |                   |
|                  | Convolution        |                   |                   |
|                  | ReLu               |                   |                   |
|                  | Pooling            |                   |                   |
|                  | InnerProduct       |                   |                   |
|                  | ReLu               |                   |                   |
|                  | Dropout            |                   |                   |
|                  | ReLu               |                   |                   |
|                  | Convolution        |                   |                   |
|                  | ReLu               |                   |                   |
|                  | Convolution        |                   |                   |
|                  | ReLU               |                   |                   |
|                  | Pooling            |                   |                   |
|                  | Reshape            |                   |                   |
| ---------------- |--------------------|-------------------|--------------------
|                  |                   LSTM                 |                   |
|                  |                   Dropout              |                   |
|                  |                 InnerProduct           |                   |
| ---------------- |--------------------|-------------------|--------------------
|                  |                         Softmax and Loss                   |


#Input:

##Samples

##Labels

##Clip_markers