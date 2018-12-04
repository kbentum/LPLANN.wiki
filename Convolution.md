# conv2d

Perform convolution on 2D input and 2D filter. Performs the convolution in place on an output pointer.

### `void conv2d_wrapper(Layer& in_layer, Layer& out_layer, int slice, bool bias)`
### `void conv2d_wrapper(Layer& in_layer, Layer& out_layer, bool bias)`
This template function accepts two Layer objects and performs convolution using the filters contained in `out_layer`. 

### Parameters:
* `Layer<T>& in_layer` - reference to layer object, with input contained in `in_layer.output`
* `Layer<T>& out_layer` - reference to layer object, with weights contained in `out_layer.weights` and output contained in `out_layer.output`
* `int slice` (optional) - if the input layer is of the Input class, `slice` selects with of the possible
input images to be input
* `bool bias` - True if a bias vector should be added to the output

### Returns:
The function returns no value, but the values of `out_layer.output` are changed in place.

