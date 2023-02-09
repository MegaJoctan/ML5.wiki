# Tensor is an Easy Way forward to Neural Nets

A tensor is an algebraic object that describes or contains a multilinear relationship between vectors and matrices. Tensors may map between different things such as vectors, scalars, and arrays. These arrays, vectors, and matrices can be described as vectors too, Bui you can think of a tensor as a matrix inside a matrix, a vector inside a vector(vector of vectors), and an array of arrays. For more info: Read [Tensors](https://en.wikipedia.org/wiki/Tensor)

![img](https://upload.wikimedia.org/wikipedia/commons/4/45/Components_stress_tensor.svg)

I have introduced a 1D Tensor to this very first version of the class as I think it is more than enough complex for all the Neural nets models we may build, also it gives us the flexible advantage while keeping track of each tensor component. _But might require us to write a little bit of code._

To understand how this tensor thing works out let's create two tensors, One for the inputs of our NN and one for the Weights.

```MQL5
#include <MALE5\Tensors.mqh>

CTensors *weight_tensor;
CTensors *input_tensors;

int OnInit()
  {
//---
   
   weight_tensor = new CTensors(2);
   input_tensors = new CTensors(2);
   
   //weight_tensor.TensorAdd()
   
   matrix input_1 = {{1,2}};
   matrix w_1 = {
                  {0.1,0.2,0.3},
                  {0.4,0.5,0.6}
                  };
                  
   input_tensors.TensorAdd(input_1,0);
   weight_tensor.TensorAdd(w_1,0);
   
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

Tensors are such a powerful thing because they are able to store a multi-dimensional matrix inside a matrix, this can help build very flexible NN architectures, and also it can help link matrices during backpropagation

**Here is the table for the functions in the current state of the class:**
| Function                       |                    Usage                                         |
| ------------------------------ | -----------------------------------------------------------------|
| `CTensors(uint DIM);        `  |  LIBRARY INITIALIZATION, DIM sets the size of the 1D tensor      |
| `bool TensorAdd(matrix &mat_, ulong POS);` | Adds a matrix to a Tensor at an index of a given POS. **returns true if successful, else returns false |
| `void TensorPrint();`          | Prints the entire tensor                                         |
| `matrix Tensor(ulong POS);`    | Returns a matrix located at a POS index in a tensor              |