References:

Project source: https://people.eecs.berkeley.edu/~lisa_anne/LRCN_video

#Network Infrastructure

| Input Layer      |       samples      |       labels      |clip_markers
| ---------------- |:-------------:| -----:|
| col 3 is      | Convolution | $1600 |
| col 2 is      | ReLu|   $12 |
| Output layer | Pooling      |    $1 |
| Output layer | LRN|    $1 |
| Output layer | Convolution |    $1 |
| Output layer | ReLu|    $1 |
| Output layer | LRN|    $1 |
| Output layer | Pooling      |    $1 |
| Output layer | Pooling      |    $1 |

#Input:

##Samples

##Labels

##Clip_markers