# MALE5: Matrix Utility

This is one of the most important classes one needs to understand because this utility file has a lot of function that helps to build the entire MALE5.

As you may know that matrices are the foundation of Machine Learning algorithms, I would recommend you have a basic knowledge of matrices and [Linear Algebra](https://en.wikipedia.org/wiki/Linear_algebra) in general.

There is a Standard Library for [Matrices and Vectors in MQL5](https://www.mql5.com/en/docs/basis/types/matrix_vector) that helps with a lot of data manipulations and helps find derivatives of matrices, loss function _ML stuff you know !!!_. This matrix utility class extends some of the functionality that is not yet available in this Standard Library at the time I'm writing this wiki.

> The index in matrices is just like in Arrays they Start from 0 row and 0 column,  meaning row 1 and column 1 respectively

Below is the overview of the Functions in the class and what they do:

|               Function                                       |                                  What it does                                        |
| ------------------------------------------------------------ | -------------------------------------------------------------------------------------|
|  `void WriteCsv(string csv_name, matrix &Matrix, string &header[], int digits=5);`  | Writes a matrix to a CSV file you assign it to.            |                                                                              
|  `matrix ReadCsvEncode(string file_name, string delimiter=",");` | Reads a CSV with string values by assigning the integers to similar strings in a column |                                
|  `matrix ReadCsv(string file_name, string delimiter=",");`  | Reads a CSV file. **Returns the matrix of those values from CSV** |
| `bool ReadCsvAsStrings(string file_name,string &array[][COLS], string delimiter=",");` | Reads the entire csv file in string formats then stores them to a dynamic array. **Returns true if successful otherwise it returns false** |
|  `matrix VectorToMatrix(const vector &v, ulong cols=1);` | Transforms the given vector to a matrix of given input columns. **It returns a Matrix** |
|  `vector MatrixToVector(const matrix &mat);` | Transforms a matrix to a vector. **Returns a Vector** |
| `vector ArrayToVector(const double &Arr[]);` <br><br>  `vector ArrayToVector(const int &Arr[]);` | **Returns a vector** with the same values as the passed/ referenced array | 
| `bool VectorToArray(const vector &v,double &arr[]);` <br><br> `bool VectorToArray(const vector &v,int &arr[]);` |  Passes the given vector to a referenced array. **Returns true(1) if successful otherwise, it returns false(zero)** |
| `void RemoveCol(matrix &mat, ulong col);` <br><br> `void RemoveMultCols(matrix &mat, int &cols[]);` | Removes a single column and Multiple columns respectively from the given matrix |
| `void VectorRemoveIndex(vector &v, ulong index);` | Just Like [Array Remove](https://www.mql5.com/en/docs/array/arrayremove). This function removes just a specific value at a given index from a vector |
| `void XandYSplitMatrices(const matrix &matrix_, matrix &xmatrix, vector &y_vector, int y_column=-1);` | Splits the matrix into independent variables matrix and a target variable vector. The y_column dictates which is the target vector, if left to default value the last column of a matrix will be treated as the dependent variable/y vector |
| `void TrainTestSplitMatrices(matrix &matrix_,matrix &x_train,vector &y_train,matrix &x_test, vector &y_test,double train_size=0.7,uint random_state=NULL);` | Just like [sklearn.train_test_split](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.train_test_split.html) This function splits the given dataset matrix into random training and testing datasets |
| `matrix DesignMatrix(matrix &x_matrix);` | Creates a [Design Matrix](https://en.wikipedia.org/wiki/Design_matrix) out of a given matrix. _**Returns a matrix**_ |
| `matrix OneHotEncoding(vector &v);` |  Create a One Hot encoded matrix from a given vector of classes. [Why is it important?](https://machinelearningmastery.com/why-one-hot-encode-data-in-machine-learning/). **_It returns a matrix_** |
| `vector Classes(vector &v);` | Returns the number of classes available in a vector of integers. For example, a vector of {1,0,0} has 2 classes This function returns the vector of classes available in a given vector. In this case, it will return {1,0} |
| `vector Random(int min, int max, int size,uint random_stat=NULL);` <br> <br>  `vector Random(double min, double max, int size,uint random_stat=NULL);`  | **Returns a vector integer and double** random generated pseudo numbers respectively |
| `vector Append(vector &v1, vector &v2);` | Appends vector v2 at the end of vector v1. **_Returns a vector_**. For example v1={1,2} v2={3,4} The returned vector will be {1,2,3,4} |
| `bool Copy(const vector &src,vector &dst,ulong src_start,ulong total=WHOLE_ARRAY);` | Like [ArrayCopy](https://www.mql5.com/en/docs/array/arraycopy), It copies one vector into another |
| `vector Search(const vector &v, int value);` | Searches a given value in the given vector v. **Returns all the index the value was found** |
| `void ReverseOrder(vector &v);` | It sorts the vector in a backward direction. For example: vector is ={1,2,3,4} will be set to {4,3,2,1} |
| `matrix DBtoMatrix(int db_handle, string table_name,string &column_names[],int total=WHOLE_ARRAY);` | Loads the Entire SQLite database to a matrix. **_Returns a matrix, of course, you think!!!_** |
| `matrix HadamardProduct(matrix &a, matrix &b);` | Element wise matrix multiplication. **returns matrix** |
| `void  Shuffle(vector &v, int random_state=-1);` <br> <br> `void  Shuffle(matrix &matrix_,int random_state=-1);` | Just like [numpy.shuffle](https://numpy.org/doc/stable/reference/random/generated/numpy.random.shuffle.html). It shuffles vector and matrices respectively |

For a more detailed explanation read this Article [https://www.mql5.com/en/articles/11858](https://www.mql5.com/en/articles/11858)
 