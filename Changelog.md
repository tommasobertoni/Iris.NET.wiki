## **v0.2**

### Name changes
- Renamed *Send* and *SendToBroadcast* to **Publish** and **PublishToBroadcast** (issue [#2](https://github.com/tommasobertoni/Iris.NET/issues/2)) - [Breaking Change]
- Renamed *IrisServerLocalNode* to **IrisLocalNode** (issue [#3](https://github.com/tommasobertoni/Iris.NET/issues/3)) - [Breaking Change]

### Behaviour changes

- [IrisPubSubRouter](https://github.com/tommasobertoni/Iris.NET/blob/2dfe84d952d1d3f2987826b06456152eae2e6bc7/Iris.NET/Iris.NET.Server/PubSub/IrisPubSubRouter.cs) supports the submit of a null content.
