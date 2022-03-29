# Graph
ordered: 
```json
{"0": ["op1", "op2"]}
```
unordered: 
```json
{"0":["op1"], "1":["op2"]}
```

Graph JSON structure
```
{
  "Graph":[], 
  "Operator":
  {
    "TopK_114" : {"name": "TopK_114"},
  }
}
```

# Operator
```json
{
  "name" : "TopK_114"
  "operator":"TopK",
  "input": {"shape":[[1]],"dtype":[["float32"]]},
  "output": {"shape":[[1]], "dtype":[["float32"]]},
  "Tensors" : {"input":[], "output":[]}, 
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
    "kernel" : {"string": "", "bytes": "", "file": ""}
  }
}
```
# Datatype  
type_string + bit_num.  
```json
{
"Integer" : ["int4", "int8", "int16", "int32", "int64"],
"Float" : ["float16", "half", "float32", "float64", "double"],
"Other" : ["char8", "char", "bool8", "bool"],
"General" : ["void32", "byte32"]
}
```

# Shape
use [-1, 2, 2] to say dynamic dimension.  
use [], [0] or [0, 0, 0] to say scalar.  
use [1], [1,2,3] to say normal shape.  
If a tensor has shape with 0 and positive integer at same time like [0, 1, 2], it will be error.