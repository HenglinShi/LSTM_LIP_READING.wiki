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
a 4-d vector with the size of 384 * 3 * 277 * 277, where 3 denotes the channel and 277 * 277 represents the image size.

However, the content of the input is strange, looks all are integers. (To check: because they are flow image)

##Labels
a vector of 384

##Clip_markers
a vector of 384


#Before reshaped data
##Labels and clip_markers are kept the same

##Sample 

net.blobs['fc6'].data.shape
output: 384 * 4096


#After Reshape
##Labels and Clip_markers
*net.blobs['reshape-label'].data.shape 
*Output: 16 * 24
16 means time variable
24 means sequence index
for inputs, 24 sequences with 16 time stamp are fed for lstm in one batch.
All sequences are preprocesses to the same length, which is 16 "time"
each column are for those frames from the same sequence, which have the same label

net.blobs['reshape-cm'].data[:,1].shape
Output: 16 * 24 
same structure with above, first line are all zero, means the start of sequences, others are 1

##Samples
net.blobs['fc6-reshape'].data.shape
Output: 16 * 24 * 4096


#As a result, inputs between our experiment and this, are same