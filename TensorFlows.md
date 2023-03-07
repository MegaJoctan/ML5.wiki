# Tensor is an Easy Way forward to Neural Nets

A tensor is an algebraic object that describes or contains a multilinear relationship between vectors and matrices. Tensors may map between different things such as vectors, scalars, and arrays. These arrays, vectors, and matrices can be described as vectors too, Bui you can think of a tensor as a matrix inside a matrix, a vector inside a vector(vector of vectors), and an array of arrays. For more info: Read [Tensors](https://en.wikipedia.org/wiki/Tensor)

![img](https://upload.wikimedia.org/wikipedia/commons/4/45/Components_stress_tensor.svg)

I have introduced a 1D Tensor to this very first version of the class as I think it is more than enough complex for all the Neural nets models we may build, also it gives us the flexible advantage while keeping track of each tensor component. _But might require us to write a little bit of code._

> Tensors are used in machine learning algorithms for operations such as matrix multiplication, convolution, and pooling. Tensors are also used for storing and manipulating the weights and biases of neural networks during training and inference. Overall, Tensors are crucial data structure in machine learning that allows for efficient computation and representation of complex data. 

To understand how this tensor thing works out let's create two tensors, One for the inputs of our NN and one for the Weights.

## Adding Matrices to Tensors

```MQL5
#include <MALE5\Tensors.mqh>

CTensors *weight_tensor; //declaring tensor for storing weights
CTensors *input_tensors; //declaring tensor for storing inputs

int OnInit()
  {
//---
   
   weight_tensor = new CTensors(2); //2 weights for the layers
   input_tensors = new CTensors(2); //2 inputs for the layers
   
   matrix input_1 = {{1,2}};
   matrix w_1 = {
                  {0.1,0.2,0.3},
                  {0.4,0.5,0.6}
                  };
                  
   input_tensors.TensorAdd(input_1,0); //Adding the input matrix at index 0 in a tensor
   weight_tensor.TensorAdd(w_1,0);     //Adding the weight matrix at index 1 in a tensor
   
   matrix input_2 = {{3,4}};
   matrix w_2 = {
                  {0.8,0.8},
                  {0.9, 0.9}
                };
   
   input_tensors.TensorAdd(input_2,1);
   weight_tensor.TensorAdd(w_2,1);
   
   Print("Input 1\n",input_tensors.Tensor(0),"\nweight 1\n",weight_tensor.Tensor(0));
   
//---

   return(INIT_SUCCEEDED);
  }
```

**Output**:

![bandicam 2023-02-09 20-03-26-659](https://user-images.githubusercontent.com/65341461/217885691-6c640efa-36d9-4fe1-9d28-3df384d5c6f9.png)

> Tensors are such a powerful thing because they are able to store multi-dimensional matrices inside a dynamic array, this can help build very flexible NN architectures, and also it can help link weights, biases, derivatives and outputs matrices during backpropagation

## Printing the Tensor
```MQL5
   Print("Weights tensor");
   
   Print("Input 1\n",input_tensors.Tensor(0),"\nweight 1\n",weight_tensor.Tensor(0));
   
   weight_tensor.TensorPrint();
```
Outputs:
```
CS	0	15:25:45.208	DB CHECK (EURUSD,D1)	Weights tensor
CS	0	15:25:45.208	DB CHECK (EURUSD,D1)	TENSOR INDEX <<0>>
CS	0	15:25:45.208	DB CHECK (EURUSD,D1)	[[0.1,0.2,0.3]
CS	0	15:25:45.208	DB CHECK (EURUSD,D1)	 [0.4,0.5,0.6]]
CS	0	15:25:45.208	DB CHECK (EURUSD,D1)	TENSOR INDEX <<1>>
CS	0	15:25:45.208	DB CHECK (EURUSD,D1)	[[0.8,0.8]
CS	0	15:25:45.208	DB CHECK (EURUSD,D1)	 [0.9,0.9]]
```

## Obtaining Matrices from Tensors
The opposite of adding matrices to tensors. Let's extract the matrices
```MQL5
   Print("Weights tensor");
   weight_tensor.TensorPrint();
```
outputs:
```
CS	0	15:34:40.467	DB CHECK (EURUSD,D1)	weights
CS	0	15:34:40.467	DB CHECK (EURUSD,D1)	[[0.1,0.2,0.3]
CS	0	15:34:40.467	DB CHECK (EURUSD,D1)	 [0.4,0.5,0.6]]
```

**Here is the table for the functions in the current state of the class:**
| Function                       |                    Usage                                         |
| ------------------------------ | -----------------------------------------------------------------|
| `CTensors(uint DIM);`          |  LIBRARY INITIALIZATION, DIM sets the size of the 1D tensor      |
| `bool TensorAdd(matrix &mat_, ulong POS);` | Adds a matrix to a Tensor at an index of a given POS. **returns true if successful, else returns false |
| `void TensorPrint();`          | Prints the entire tensor                                         |
| `matrix Tensor(ulong POS);`    | Returns a matrix located at a POS index in a tensor              |
| `TensorFill(double value)`     | Fills the entire tensor with a given value                       |
| `bool TensorAppend(vector &v, ulong POS)` | Appends a given vector to a matrix at POS index in a tensor |