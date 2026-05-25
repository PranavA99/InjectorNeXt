# InjectorNeXt

InjectorNeXt is a SwinNeXt (a hybrid architecture paradigm that combines the local extraction capability of ConvNeXt and the global context learning of Swin Transformer) model. The architecture consists of the **Feature Injection (FI)** module, that combine the feature maps of the Swin and ConvNeXt branches at each stage through **cross-attention**. The complete architecture is in the image given below.

![Fig. 1: InjectorNeXt architecture](./graphs/Model_architecture.png)

The model was able to attain an accuracy of $96.16$% on the [NWPU-RESISC45](https://www.kaggle.com/datasets/aqibrehmanpirzada/nwpuresisc45) dataset.