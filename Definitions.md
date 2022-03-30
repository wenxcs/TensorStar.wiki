# Core definitions

Core definitions should be equivilent to ONNX but will modified for execution, such as:
1. Tensor attribute will be extracted as standalone node
2. Padding attribute will be extracted as standalone node

## Graph
Graph JSON structure
```
{
  "graph":[
    "op0": [],
    "op1": [],
    "op2": ["op0", "op1"],
  ], 
  "operator":
  {
    "TopK_114" : {"name": "TopK_114"},
  }，
  "version" : "v0.0.1+draft"
}
```

## Operator
```json
{
  "name" : "TopK_114"
  "operator":"TopK",
  "input": {"shape":[[1]],"dtype":[["float32"]]},
  "output": {"shape":[[1]], "dtype":[["float32"]]},
  "config": 
  {
    "version":"onnx/opset9/0.1.0",
    "k" : 1,
    "sort" : 1,
    "axis" : 0,
    "bytes_example_0": {"bytes": "0AFC8901", "dtype": "float16"},
    "bytes_example_1": {"file" : "./weight_0.bin", "offset" : 0, "length" : 256, "dtype": "float16"},
  },
  "kernel":
  {
    "runtime": "llvm",
    "kernel" : {"string": "", "bytes": "", "file": ""},
    "tensors" : {"input":[], "output":[]}, 
  }
}
```
## Datatype  
type_string + bit_num.  
```json
{
"integer" : ["int4", "int8", "int16", "int32", "int64"],
"float" : ["float16", "half", "float32", "float64", "double"],
"other" : ["char8", "char", "bool8", "bool"],
"general" : ["void32", "byte32"]
}

{
  "dtype": 
  {
    "int4" : 
    {
      "type" : "integer",
      "bit" : 4
    }
  }
}
```

## Shape
use [-1, 2, 2] to say dynamic dimension.  
use [], [0] or [0, 0, 0] to say scalar.  
use [1], [1,2,3] to say normal shape.  
If a tensor has shape with 0 and positive integer at same time like [0, 1, 2], it will be error.

# Solutions
## Extension
Kernel will be executed by target "runtime".  
## Control-flow  
Control-flow could be implemented by using python code/or using graph alter interface: dynamically change what would be executed next.
Maybe there will be a "python" runtime.
## Dynamic Execution
