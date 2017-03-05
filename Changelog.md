# **v0.2**

## Name changes
*[Breaking Changes]*
- Renamed *Send* and *SendToBroadcast* into **Publish** and **PublishToBroadcast** (issue [#2](https://github.com/tommasobertoni/Iris.NET/issues/2))
- Renamed *IrisServerLocalNode* into **IrisLocalNode** (issue [#3](https://github.com/tommasobertoni/Iris.NET/issues/3))
- Renamed *IrisClientRemoteNode* into **IrisRemoteClientNode**

## Behaviour changes

- [IrisPubSubRouter](https://github.com/tommasobertoni/Iris.NET/blob/2dfe84d952d1d3f2987826b06456152eae2e6bc7/Iris.NET/Iris.NET.Server/PubSub/IrisPubSubRouter.cs) supports the submit of a null content.

## API changes
*[Breaking Changes]*
- Methods declared in [IIrisNode](https://github.com/tommasobertoni/Iris.NET/blob/dev/Iris.NET/Iris.NET.Common/Nodes/IIrisNode.cs) (*Publish*, *PublishToBroadcast*, *Subscribe*...) return `Task<T>`, and so do every "node" implementation.

## Dependencies

- Microsoft.Bcl, Microsoft.Bcl.Async, Microsoft.Bcl.Build (`async/await` compatibility for .NET 4.0)