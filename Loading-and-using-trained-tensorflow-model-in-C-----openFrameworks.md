# Short Version
* The trained model needs to be exported as a single self contained, pruned and frozen graph definition protobuf (.pb).
* Any operators used for input (feeding) and fetching (output) needs to have a name, that you know.

# Long Version
A common overview of setting up and training a model in tensorflow can be summarised as:

* define a [model architecture](https://www.tensorflow.org/get_started/graph_viz) (aka **graph definition** aka **graph_def**)
* this consists of a bunch of **nodes** (aka **operators** aka **ops**), which include all kinds of mathematical operations, **variables**, [etc](https://www.tensorflow.org/api_docs/python/)
* do a bunch of other things (e.g. define some kind of a cost function that needs to be minimised, choose an optimisation algorithm etc)
* train (run the optimisation)

**The act of training modifies the _variables_ such that the cost function is minimised**

Currently the most popular environment for building and training models is the tensorflow python API. It is the most complete API, and most of the tensorflow community use it, and most examples out there are in python. 


## Saving and Loading Trained Models
When it comes to saving and loading a trained tensorflow model there are a few options and gotchas. 

### Saving checkpoint files
This is what most examples do and it's the easiest and most convenient. As the model is training, it's wise to regularly save checkpoint files using [tf.train.Saver](https://www.tensorflow.org/programmers_guide/variables). This way if the training crashes or ends before converging, one can carry on training from the last checkpoint. 

However, this format is not suitable for distribution, as it does not contain the *model architecture*. It only contains the values of the variables. In order to load and use checkpoint files, one must first construct the architecture exactly as it was when the checkpoint file was saved, and then load the checkpoint file. 

For this reason, most python tensorflow examples first build the architecture by code, and then load the checkpoint file. In fact they use the same architecture building code for training and for inference, by simply including the same .py file. This is great for python users, but not for model distribution.


### Saving graph_def
The function [tf.train.write_graph](https://www.tensorflow.org/api_docs/python/tf/train/write_graph) saves the current graph_def (i.e. architecture) to a single binary (or text) file. However, this simply saves the *architecture* and not the *values of the variables*. So it cannot be used to distribute the trained model. 


### Metagraph
It seems clear that one needs to distribute the graph_def and checkpoint file to distribute a trained model. To avoid the countless workarounds floating in countless github issues and stackoverflow questions, more recently [a metagraph API](https://www.tensorflow.org/programmers_guide/meta_graph) was introduced. This is a simple way of combining the above two into a single file, which is great.

Unfortunately, as far as I know, there is currently no C++ API to load checkpoint files or metagraph files. 

### Graph Freezing (and pruning)
Graph **freezing** is a process whereby after training, the *variables* in a graph are replaced by *constants* of the same value (bear in mind there might be millions of variables in a graph). Also, it's common to **prune** the graph, i.e. remove parts of the graph which is only needed for training, and not necessary for inference (e.g. all the stuff used for calculating the cost, managing gradients etc). Once *pruned* and *frozen*, the graph_def can be saved as normal with [tf.train.write_graph](https://www.tensorflow.org/api_docs/python/tf/train/write_graph) and it will contain the trained variable values (as constants) and will not have any unnecessary nodes.

Tensorflow provide a utility to do this called [freeze_graph.py](https://github.com/tensorflow/tensorflow/blob/master/tensorflow/python/tools/freeze_graph.py). This takes a graph_def file (which contains the architecture), a checkpoint file (which contains the values of the variables), and a list of desired output nodes (so the utility can determine how to prune the graph). The utility then prunes, freezes, and saves a graph_def file. 

Alternatively, there are a few inbuilt tensorflow utility functions to do this as well, e.g. [tf.graph_util.convert_variables_to_constants](https://www.tensorflow.org/api_docs/python/tf/graph_util). I demonstrate this in https://github.com/memo/char-rnn-tensorflow/blob/master/sample.py and https://github.com/memo/write-rnn-tensorflow/blob/master/sample.py.


## Referencing Nodes for Feed and Fetch. 

The basic idea of 'running a model' for inference in tensorflow is that you 'feed' various input nodes some data, and you request to 'fetch' the output of various other nodes in the graph. There isn't necessarily one input and one output. The architecture can be quite complicated, hence it's called a '[graph]'(https://www.tensorflow.org/get_started/graph_viz). This is why we need to specifically indicate which bits of data we are feeding to which nodes, and which nodes we would like to fetch the output from. E.g. The python code below feeds `data1` to `inode1`, `data2` to `inode2`, `data3` to `inode3`. Then it runs the model (i.e. pipes that data through all of the operators in the computation graph), and returns the results of `onode1` and `onode2`, and saves them in the variables `output1` and `output2`. 

   output1, output2 = session.run([onode1, onode2], {inode1: data1, inode2: data2, inode3: data3})

As you can see, we need a way of referencing the nodes in the graph. 

As mentioned previously, currently most python tensorflow examples build the architecture by code, and then save and load checkpoint files to restore variable values. When they need to reference nodes, they simply reference the nodes directly via the variable that addresses it, just like in the example above. 

However, if we were to load a frozen graph, e.g. in C++, then we don't have access to the variables that address the nodes. But we can reference them by *name*. This means that when building the model architecture, it helps to give special nodes (i.e. nodes that we'd like to write to and read from) memorable and easily identifiable names. This does not mean the names of the variables that we store the nodes in, but the actual names given to the 'name' parameter of the node. And if the node doesn't have a name parameter (some ops don't have names), then we might need to add extra nodes to be able to write to or read from.

E.g. [this commit](https://github.com/memo/write-rnn-tensorflow/commit/ddcf4c0838eed0580386f43de4e6f45bf04d6828) does exactly that. 

In line 34 `self.input_data = tf.placeholder(dtype=tf.float32, shape=[None, args.seq_length, 3], name='data_in')` the name by which this node is referenced is `data_in` *not* input_data. The latter is the name of the variable which can only be used within this python program. The name that gets saved in the graph_def is `data_in`.

You will see quite a few `tf.identity` commands. E.g. line 52, 119-125. These are there simply to give the nodes a name. I.e. they take a node, add another node to it (which doesn't do much, just identity transform), but crucially, that node can have a name, which will be saved in the frozen graph can later be accessed in C++. (Note, tf.identity also merges multiple tensors together, but that's another detail).


https://www.tensorflow.org/get_started/get_started