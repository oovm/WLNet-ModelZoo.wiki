## Why there are so many different formats?

Because the LORD said, Behold, the programmers are one, and they have all one format; and this they begin to do: and now nothing will be restrained from them, which they have imagined to do.
Go to, let us create new frameworks, and there confound their format, that they may not understand one another's program.

## Well, how could we build this?

**Conversion scripts are available for all models.**

**If there is anything you don't understand, you can ask questions on the issue page.**

### Do we have powerful conversion tools?

You may have heard of some automatic conversion tools, such as [MMdnn](https://github.com/Microsoft/MMdnn) or some of the ones listed in [DL-Models-Convertor](https://github.com/ysh329/deep-learning-model-convertor), but we never use those, all the models here are manually converted.

If you build a deep neural network yourself, you can understand the transition between models, not as simple as API string replacement.

Except for humans, only artificial intelligence can convert artificial intelligence, and using simple tools is an unrealistic fantasy.

For example, this is an LSTM structure, derived from the exported tensorflow prototxt.

![LSTM](https://user-images.githubusercontent.com/17541209/48565019-855e8180-e932-11e8-963a-e775fcdc3848.png)

Simple gadgets can't analyze basic Units like LSTM, GRU or even BatchNorm, let alone ResBlock and even more complex structures.

Think about why we want to convert the model. If it is just to be able to run, why bother to do the conversion?

We are trying to adjust the network better and more flexibly, and reuse the network. The network structure is crucial, but all the export formats destroy the structure, and the nodes of the network become a group of things that are difficult to understand.

### Aha, I have the courage to build the Tower of Babel

Good luck, and we have some powerful auxiliary tool.

[Netron](https://github.com/lutzroeder/netron) is able to visualize the network, which is very helpful for understanding the network structure.

Netron is very effective for caffe, mxnet and keras networks, but it is a bit worse for tensorflow, because tf's API is very confusing. There is almost not work for pytorch, which is related to `pth` packaging and must be converted to onnx to be visualized, but absolutely most of the time you can't convert to onnx.

*They advocate the onnx format, but they have piles of bugs. pytorch's support for onnx is not as good as mxnet. Do they really value building the Tower of Babel?*
