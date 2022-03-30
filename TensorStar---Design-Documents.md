# Welcome to the TensorStar wiki!

## What is TensorStar?   
TensorStar is a very flexiable tool to invok tensor level JIT engine or runtime. It's for kernel validation and prototype testing. Users can contribute all kinds of kernels into TensorStar.
TensorStar will not ensure kernel coverage, it only provide user with Core Graph/DS and kernel interface. It may comes with a common workspace which contains some common kernels.

## What does TensorStar have?   
[1] ONNX/ORT/Pytorch Support: very easy to use in your project   
[2] Flexiable JSON format of core data structure   
[3] Several intergrated runtime: TVM, TensorRT, CUPY, DXPY   
[4] Distributed tensor acceleration support   

## Folder structure   
(runtime(base(), llvm(), tvm(), cupy(), dxpy(), cpu(), cross())   
graph(onnx(), graph(), subgraph(), kernel(), operator())     
workspace(default(kernel(), optimization(), data())))   
