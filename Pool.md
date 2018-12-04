# pool

Perform pooling on 2D input.

<b><pre>
template <typename T1, typename T2>
void pool_wrapper(Layer<T1>& in_layer, Layer<T2>& out_layer, int pool_type)
</pre></b>

This template performs MxN pooling on the input layer. M and N are defined in the `out_layer` object. Pooling can be by the maximum, average, or zero pooling (used for binary pooling).

### Parameters:
* `Layer<T>& in_layer` - reference to layer object, with input contained in `in_layer.output`
* `Layer<T>& out_layer` - reference to layer object, with output contained in `out_layer.output`
* `int pool_type` - input is enum, possible options: `MAX, AVERAGE, ZERO`

### Returns:
The function returns no value, but the values of `out_layer.output` are changed in place.

## Example:
```
std::vector<int> input_dimensions = {28,28,1};
Input<float> input = input(input_dimensions, 10); 
Layer<float> pool1( input_dimensions, POOL, std::vector<int>{2,2});  

pool_wrapper(input, pool1, MAX); //Reduces input_dimensions to {14,14,1};
```