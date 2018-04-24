# Sravani Konujula
## 16230172
## class id:- 23

### Introduction 
### The main aim of this task is to implement text classification using the CNN with different data

### Objectives

##### o	To Display the graph in the Tensor Board using tensor flow
##### o	Switch the hyper parameter from one value to other value and note the reports
##### o	Compare the reports and examine the difference

### Approaches/Methods
#### Convolutional Neural Networks are identical to Neural networks which are inclusive of neurons with measurable weight and bias.
##### This consists of layers
##### o	Convolutional Layer
##### o	Pooling Layer 
##### o	Fully-Connected Layer

#### Convolutional Layer
###### This layer is important building block of CNN which performs computational huge lifting
#### Pooling Layer
###### o	This layer is fitted between ConvNet architecture.
###### o	This layer works very independent on depth of slice with MAX operation.
###### o	Works on volume size having W×H×D
#### Fully-Connected Layer
##### This have full of connections with complete activations with prior layers and that is done with matrix multiplications

### Workflow
##### o	Required libraries are to be imported such as Numpy, Pandas, text CNN
##### o	Parameters are considered for Data, Model and Training
##### o	Data to be used for pre-processing
##### o	Load the wanted data and build vocabulary then shuffle randomly
##### o	Splitting is done as the test and train data
##### o	Cross validation must be done after training the data 
##### o	Train the procedure 
##### o	Note the reports for gradient and sparsity
##### o	Summarize the loss and accuracy
##### o	Note the checkpoints
##### o	Train the loop for every set
##### o	Evaluate parameters
##### o	Epoch number of operations 
##### o	Tensor Boards graphs are displayed 

### Datasets
##### o	Consumer complaints dataset with total number of 11 classes.

### Parameters
[[https://github.com/sravanikonujula/Deep-Learning/blob/master/L2-output%20screen1.PNG]]
 
### Configuration
##### Pycharm
##### Python: 2.7.13
##### Tensor Flow

### Evaluation & Discussion
#### o	Code snippet
##### Text_CNN
[[https://github.com/sravanikonujula/Deep-Learning/blob/master/L2-Txt1.PNG]]
[[https://github.com/sravanikonujula/Deep-Learning/blob/master/L2-Txt2.PNG]]
##### Train data
[[https://github.com/sravanikonujula/Deep-Learning/blob/master/L2-Tr1.PNG]]
[[https://github.com/sravanikonujula/Deep-Learning/blob/master/L2-Tr2.PNG]]
[[https://github.com/sravanikonujula/Deep-Learning/blob/master/L2-Tr3.PNG]]
#### o	Output
[[https://github.com/sravanikonujula/Deep-Learning/blob/master/L2-output%20screen2.PNG]]
#### o	Tensor flow graph
[[https://github.com/sravanikonujula/Deep-Learning/blob/master/L2-TF%20chart.PNG]]
[[https://github.com/sravanikonujula/Deep-Learning/blob/master/L2-TF%20GPH1.PNG]]
[[https://github.com/sravanikonujula/Deep-Learning/blob/master/L2-TF%20GPH2.PNG]]

### Conclusion
##### By using tensor flow the code both deploy and debug has done.
##### By CNN increment of accuracy got satisfied.
##### There is a chance of increment in both accuracy and complexity if we use RNN’s and LSTM’s

### References
##### http://cs231n.github.io/convolutional-networks/



