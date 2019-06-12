Welcome to the Keras-in-cosmology wiki!

## 1. Install Keras 

`$ conda create -n tf python=2.7 keras tensorflow pandas matplotlib jupyter nb_conda scikit-learn`

new environment name ***tf*** 

activate and deactivate the environment as 
```
$ source activate tf
$ source deactivate
```
check envs 
```
$ conda info --envs
```
Install INFO: 
[Example 1](https://dzubo.github.io/python/keras/2017/02/28/how-to-install-keras-with-tensorflow-us.html)
[Example 2](https://www.dataweekends.com/blog/2017/03/09/set-up-your-mac-for-deep-learning-with-python-keras-and-tensorflow)

### 1.1. Install Keras with `tensorflow-gpu` 

To install nvidia `driver, cuda, cudnn` on Ubuntu, follow [my wiki](https://github.com/shongscience/misc/wiki/Install-cuda-and-tensorflow-gpu-on-Ubuntu)

Then, 

```$ conda create -n tfgpu python=2.7 keras tensorflow-gpu pandas matplotlib jupyter nb_conda```

### 1.2. Connecting Jupyter Notebook to a remove Linux Node 

#### On the remote Linux Node 

Launch a Jupyter Notebook without browser: 

```
shong@slave4:~$ source activate tfgpu
shong@slave4:~$ jupyter notebook --no-browser --port=9999
```

#### On the local 

```SSH``` to the remote Linux Node as, 

```ssh -N -L localhost:9998:localhost:9999 shong@slave4``` 

Then, launch a browser and connect to the remote Jupyter Notebook through ```localhost:9998``` port


## 2. Hello! Handwriting

### 2.1 Multi-layer Perceptrons 

Following [this link](https://machinelearningmastery.com/handwritten-digit-recognition-using-convolutional-neural-networks-python-keras/)

My version of ipynb is here 

### 2.2 Visualizing the Neural Network 

[VizLink](https://keras.io/visualization/)

Install `pydot`

## 3. 3D-Shape Classifier : Voxels vs. Direct Position Vectors

tba




## 4. Keras on Spark Cluster 

Here are some options: [blog1](https://towardsdatascience.com/deep-learning-with-apache-spark-part-1-6d397c16abd) and [blog2](https://towardsdatascience.com/deep-learning-with-apache-spark-part-2-2a2938a36d35)

And I guess the **Project Hydrogen** is the official(?) solution from Apache Spark Developer about how to run ```tensorflow``` on Spark in Distributed Scheme. 