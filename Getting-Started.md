# Installation
LPLANN can be easily built using CMake. To build, simply clone the repository and build as follows:
```
git clone https://github.com/kbentum/LPLANN.git
cd LPLANN
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
make
```
This will create an executable `LPLANN/build/test/Test` which will run the accompanying demo code.
Demo code requires OpenCV 3.0 and CMake 3.9 or higher.

Aside from the demo code, LPLANN requires OpenMP to be installed.

# Creating a network

There are three steps to creating and executing a network. First, Layer objects are initialized and memory is allocated. Next, weights are loaded from memory. Last, functions to perform operations are called. 

### Initializing a network
To initialize a network, you must specify input dimensions, as well 
as necessary parameters for each layer. Here is a basic example for a 
convolutional network:
```
std::vector<int> input_dimensions = {28, 28, 1};  //Rows, columns, and image channels
Input<float> input = input(input_dimensions, 10); //Input layer is initialized with space for 10 input images
Layer<float> conv1( input_dimensions, CONV2D,     //2D convolution with 3x3 filter    {28,28,64}
        std::vector<int>{3,3,1,64});          
Layer<float> pool1( input_dimensions, MAX_POOL, std::vector<int>{2,2});  //2x2 Max pooling     {14,14,64}
Layer<fixed8> drop1( input_dimensions, FIX_PRECISION);                   //Convert from float to 8-bit fixed point
Layer<fixed8> conv2( input_dimensions, CONV2D,    //2D convolution with 3x3 filter    {14,14,128}
        std::vector<int>{3,3,64,128});  
Layer<fixed8> pool2( input_dimensions, MAX_POOL, std::vector<int>{2,2}); //2x2 Max pooling    {7,7,128}
Layer<fixed8> flat( input_dimensions, FLATTEN);                          //Flatten the input    {6272}
Layer<fixed8> fc1( input_dimensions, FC, 1024);                          //Matrix multiply      {1024}
Layer<fixed8> fc2( input_dimensions, FC, 10);                            //Matrix multiply      {10}
```

In the first line, the input dimensions are specified. 

In the second line, the input object is initialized, and space is reserved for 10 input images.

In the third line, the first convolutional layer is declared. The input dimensions are changed from {28,28,1} to {28,28,64}.

In the fourth line, max pooling layer will reduce input dimensions from {24,24,64} to {14,14,64}.

In the fifth line, the input values and weights will be changed to 8-bit fixed point precision.

This section of code initializes the necessary network objects. The memory required for each operation is allocated dynamically. As you can see, the value of input_dimensions is adjusted after each layer, and each layer automatically accepts the new dimensions.

### Loading weights from memory
By default, LPLANN reads weights from a NumPy `.npy` or `.npz` file. Be aware that by default, TensorFlow actually performs correlation instead of convolution, so rotating the input matrix by 180 degrees before loading weights is necessary: `mat = np.fliplr(np.flipud(mat))` in Python. Weights are read as follows:

```
conv1.load_weights("weights.npz", "arr_0"); 
conv2.load_weights("weights.npz", "arr_1"); 
fc1.load_weights("weights.npz", "arr_2"); 
fc2.load_weights("weights.npz", "arr_3"); 
```

### Executing a forward pass of the network
Template operations are wrapped in functions, and accept any of the LPLANN types. Each function call performs 
the stated operations on the input Layer and stores values in the output Layer.
```
//Run operations
conv2d_wrapper(input, conv1, true);
pool_wrapper(conv1, pool1, true);
conv2d_wrapper(pool1, conv2, true);
pool_wrapper(conv2, pool2, true);
fc_wrapper(pool2, fc1, true);
relu_wrapper(fc1, fc1, true);
fc_wrapper(fc1, fc2, true);
relu_wrapper(fc2, fc2, true);
```