We recommend programmers follow the methodology described here when using GSParLib Pattern Interface.

## Map pattern
To use the Map pattern, programmers may follow three simple steps:
1. identify where are the stateless data-parallel regions of the code to apply the Map pattern;
2. check whether the operation computed in the data-parallel region is compatible with CUDA C or OpenCL C, which is a requirement for GSParLib's GPU kernel code; and
3. define the Map pattern object with the GPU kernel core, configure the desired properties such as batch size and device to be used when executing the pattern, and set the pattern's parameters.

In the following image we use the `GSPAR_STRINGIZE_SOURCE` macro to pass the GPU kernel code to the pattern, which is a code wrapper.

![Methodology to use GSParLib's Map pattern](https://github.com/GMAP/GSParLib/assets/6664617/098ef74f-0b36-4e5a-99ae-d73f74984705)

## Reduce pattern
The methodology to use the Reduce pattern comprises two steps:
1. check if there is a data container that is being reduced to a single value by a binary associative and commutative operator; and
2. define the Reduce pattern object with the output name, input name, and operator, configure the desired properties such as the device to be used when executing the pattern, and set the pattern's parameters.

In the following image we are setting `total` as the output name, `vec` as the input name, and `+` as the operator.

![Methodology to use GSParLib's Reduce pattern](https://github.com/GMAP/GSParLib/assets/6664617/b8f00c6c-27de-4427-8e08-432b398eb160)

