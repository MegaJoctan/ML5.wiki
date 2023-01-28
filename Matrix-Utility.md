# MALE5: Matrix Utility

This is one of the most important classes one needs to understand because this utility file has a lot of function that helps to build the entire MALE5.

As you may know that matrices are the foundation of Machine Learning algorithms, I would recommend you have a basic knowledge of matrices and [Linear Algebra](https://en.wikipedia.org/wiki/Linear_algebra) in general.

There is a Standard Library for [Matrices and Vectors in MQL5](https://www.mql5.com/en/docs/basis/types/matrix_vector) that helps with a lot of data manipulations and helps find derivatives of matrices, loss function _ML stuff you know !!!_. This matrix utility class extends some of the functionality that is not yet available in this Standard Library at the time I'm writing this wiki.

Below is the overview of the Functions in the class and what they do:

|               Function                                       |                                  What it does                                        |
| ------------------------------------------------------------ | -------------------------------------------------------------------------------------|
|  `void WriteCsv(string csv_name, matrix &Matrix, string &header[], int digits=5);`  | Writes a matrix to a CSV file you assign it to.            |                                                                              
|  `matrix ReadCsvEncode(string file_name, string delimiter=",");` | Reads a CSV with string values by assigning the integers to similar strings in a column |                                
|  `matrix ReadCsv(string file_name, string delimiter=",");`  | Reads a CSV file. **Returns the matrix of those values from CSV** |
|  `matrix VectorToMatrix(const vector &v, ulong cols=1);` | Transforms the given vector to a matrix of given input columns. **It returns a Matrix** |
|  `vector MatrixToVector(const matrix &mat);` | Transforms a matrix to a vector. **Returns a Vector** |
| `vector ArrayToVector(const double &Arr[]);`  `vector ArrayToVector(const int &Arr[]);` | **Returns a vector** with the same values as the passed/ referenced array | 
| `bool VectorToArray(const vector &v,double &arr[]);` `bool VectorToArray(const vector &v,int &arr[]);` |  Passes the given vector to a referenced array. **Returns true(1) if successful otherwise, it returns false(zero)** |

  