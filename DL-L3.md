# Sravani Konujula
## 16230172
## Class-ID/23

## LAB Assignment-3

### Introduction

#### The main aim is to implement the text classification using CNN model, RNN model, LSTM model with new data set and compared results obtained.
### CNN
#### Convolutional Neural Networks are identical to Neural networks which are inclusive of neurons with measurable weight and bias.
##### This consists of layers
##### o	Convolutional Layer
##### o	Pooling Layer 
##### o	Fully-Connected Layer

### RNN
#### Recurrent neural networks address this issue. They are networks with loops in them, allowing information to persist.
[[https://github.com/sravanikonujula/Deep-Learning/blob/master/DL-Lab3/Documentation/RNN1.PNG]]
### LSTM
#### Long Short Term Memory networks – usually just called “LSTMs” – are a special kind of RNN, helps to learn long-term dependencie used to solve a large variety of problems, and are now widely used.
#### LSTMs are explicitly designed to avoid the long-term dependency problem. All recurrent neural networks have the form of a chain of repeating modules of neural network. In standard RNNs, this repeating module will have a very simple structure, such as a single tanh layer.
[[https://github.com/sravanikonujula/Deep-Learning/blob/master/DL-Lab3/Documentation/LSTM.PNG]]
### Objectives
#### To compare the accuracy results between RNN, CNN, LSTM. 

### Approaches/Methods
#### Upload the dataset from the regret and later load it.
#### Later train it and evaluate it.
#### By setting the parameters and hiding layers run the code to get wanted results.  

### Workflow
#### o	Required libraries are to be imported such as Numpy, Pandas, Keras, text CNN, RNN, LSTM
#### o	Parameters are considered for Data, Model and Training
#### o	Data to be used for pre-processing
#### o	Load the wanted data and build vocabulary then shuffle randomly
#### o	Splitting is done as the test and train data
#### o	Cross validation must be done after training the data 
#### o	Train the procedure 
#### o	Placeholders are created.
#### o	Summarize the loss and accuracy
#### o	Evaluate parameters
#### o	Observe the results

### Datasets
##### The data set considered is regret.txt 

### Parameters
#### For CNN
[[https://github.com/sravanikonujula/Deep-Learning/blob/master/DL-Lab3/Documentation/CNN-parameeters.PNG]]
 
#### For RNN
 [[https://github.com/sravanikonujula/Deep-Learning/blob/master/DL-Lab3/Documentation/RNN-parameters.PNG]]

#### For LSTM
 [[https://github.com/sravanikonujula/Deep-Learning/blob/master/DL-Lab3/Documentation/LSTM-parameters.PNG]]

### Configuration
#### Pycharm
#### Python: 2.7.13
#### Tensor Flow
#### Keras

### Evaluation & Discussion
#### Output for LSTM
[[https://github.com/sravanikonujula/Deep-Learning/blob/master/DL-Lab3/Documentation/LSTM-Output.PNG]]

#### Output for RNN
[[https://github.com/sravanikonujula/Deep-Learning/blob/master/DL-Lab3/Documentation/RNN-output.PNG]]
 
#### Output for CNN
 [[https://github.com/sravanikonujula/Deep-Learning/blob/master/DL-Lab3/Documentation/CNN-output.PNG]]

### Conclusion
#### From the above screenshots we can observe that CNN performance is too good compared than the other too. So, CNN is best and Later LSTM compared to RNN. The ranking will be CNN, LSTM, RNN.

### References
#### http://colah.github.io/posts/2015-08-Understanding-LSTMs/

