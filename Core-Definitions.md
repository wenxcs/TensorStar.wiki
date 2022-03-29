1. Graph

2. Operator
`{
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
    "bytes_example_0": {"bytes": "0AFC8901"},
    "bytes_example_1": {"file" : "./weight_0.bin", "offset" : 0, "length" : 256},
  },
  "kernel":
  {
    "runtime":"",
    "device_function":"",
    "device_call":"",
    "host_function":"",
    "host_call":"",
  }
}`

3. Datatype: type_string + bit_num
`{
"Integer" : ["int4", "int8", "int16", "int32", "int64"],
"Float" : ["float16", "half", "float32", "float64", "double"],
"Other" : ["char8", "char", "bool8", "bool"],
"General" : ["void32", "byte32"]
}`