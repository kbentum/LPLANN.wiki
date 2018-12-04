# ReLU


<b><pre>
template <typename T1, typename T2>
void relu_wrapper(Layer<T1>& input, Layer<T2>& output)
</pre></b>

This template performs the ReLU activation function, `max(in_value, 0)` on each value in the input layer.

### Parameters:
* `Layer<T>& in_layer` - reference to layer object, with input contained in `in_layer.output`
* `Layer<T>& out_layer` - reference to layer object, with output contained in `out_layer.output`

### Returns:
The function returns no value, but the values of `out_layer.output` are changed in place. 

## Example:
```
std::vector<int> input_dimensions = {28,28,1};
Input<float> input = input(input_dimensions, 10); 
Layer<float> relu1( input_dimensions, ACTIVATION, std::vector<int>{2,2});  

relu_wrapper(input, relu1); //Zeros out all negative values
```
If memory usage is a limiting factor, you can call the following to change values in place.
```
relu_wrapper(input, input); //Zeros out all negative values
```
