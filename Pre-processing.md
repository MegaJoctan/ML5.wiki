## Pre-Processing library

This library contains techniques to normalize and reverse-normalize the given datasets in a matrix form. This library is a short one and contains only three normalization techniques which are 

* Min-Max Sclaer
* Mean Normalization
* Standardization/ Z-score Normalization

## Min-Max Scaler
MinMaxScaler is a normalization technique that scales the values of a numeric feature to a fixed range of [0, 1]. This technique works by subtracting the minimum value of the feature and then dividing by the range (max-min) of the feature.

The formula for MinMaxScaler normalization is as follows:

`X_norm = (X - X_min) / (X_max - X_min)`

Where:

_X is the original feature value_

_X_min is the minimum value of the feature_

_X_max is the maximum value of the feature_

_X_norm is the normalized feature value_

This technique is useful when you have features with different scales and ranges and you want to bring them to a common scale. MinMaxScaler ensures that all the features are on the same scale, which is especially important when working with machine learning algorithms that are sensitive to the scale of the input features.

One potential issue with MinMaxScaler is that it can be sensitive to outliers. If the range of the feature is dominated by a few extreme values, then the rest of the values may be compressed to a very small range. In such cases, it may be better to use a different normalization technique such as StandardScaler, which is less sensitive to outliers.

## Mean Normalization
Mean normalization is another technique for normalizing numeric features. It works by subtracting the mean of the feature from each value and then dividing it by the range (max-min) of the feature.

The formula for mean normalization is as follows:

`X_norm = (X - X_mean) / (X_max - X_min)`

Where:

_X is the original feature value_
_X_mean is the mean of the feature_
_X_min is the minimum value of the feature_
_X_max is the maximum value of the feature_
_X_norm is the normalized feature value_

Mean normalization has the advantage of centering the data around 0, which can be useful in some cases. It can also handle features with negative values, unlike MinMaxScaler.

One potential issue with mean normalization is that it is also sensitive to outliers. If the feature contains extreme values, the normalization process may compress the remaining values into a narrow range, leading to a loss of information.

In summary, both MinMaxScaler and mean normalization are techniques for scaling and normalizing numeric features. The choice of which technique to use depends on the specific requirements of the problem at hand and the characteristics of the data.

## Standardization/ Z-score Normalization
Standardization, also known as Z-score normalization, is another commonly used technique for normalizing numeric features. Unlike MinMaxScaler and mean normalization, standardization does not scale the values to a fixed range. Instead, it transforms the values to have a mean of 0 and a standard deviation of 1.

The formula for standardization is as follows:

`X_norm = (X - X_mean) / X_std`

Where:

_X is the original feature value_
_X_mean is the mean of the feature_
_X_std is the standard deviation of the feature_
_X_norm is the normalized feature value_

Standardization has several advantages. It is less sensitive to outliers than MinMaxScaler and mean-normalization since it is based on the mean and standard deviation rather than the range of the values. It also works well with machine learning algorithms that assume normally distributed data.

One potential issue with standardization is that it may not work well with features that have a skewed distribution. In such cases, a different normalization technique may be more appropriate.

In summary, standardization is a powerful normalization technique that transforms data to have a mean of 0 and a standard deviation of 1. It is useful for data that are normally distributed and less sensitive to outliers.

To get started you need to import the Library and give it the type of data you are working with;
```MQL5
#include <MALE5\preprocessing.mqh>
CPreprocessing<vector, matrix> *norm_x;
```

## Initiating Preprocessing Class
The preprocessing class could be Instantiated using one of the following;
- `CPreprocessing<vector, matrix> *norm_x;`  For working with [double](https://www.mql5.com/en/docs/basis/types/double) values available in both vectors and matrices

- `CPreprocessing<vectorf, matrixf> *norm_x;`  For working with [float](https://www.mql5.com/en/docs/basis/types/double) values available in both vectors and matrices

- `CPreprocessing<vectorc, matrixc> *norm_x;` For working with [complex](https://www.mql5.com/en/docs/basis/types/complex) values available in both vectors and matrices

## Inside Oninit function
```MQL5
  matrix data = {
                  {10,100},
                  {20,200},
                  {30,300}
                };
    
    Print("Before MIN-MAX SCALER\n",data);
    
    norm_x = new CPreprocessing<vector,matrix>(data, NORM_MIN_MAX_SCALER);
    
    Print("After MIN-MAX SCALER\n",data);
``` 
Once a class is initiated, give it the matrix to normalize, and the type of normalization technique you want to use among the below, techniques.
```MQL5
   NORM_MIN_MAX_SCALER 
   NORM_MEAN_NORM      
   NORM_STANDARDIZATION
```
You will be good to go at this point, It is good to know that you can use pre-loaded normalization parameters for a dataset that was normalized somewhere, to achieve that you just need to call one among the following class constructors
```MQL5
CPreprocessing(T_vector &mean_norm_max, T_vector &mean_norm_mean, T_vector &mean_norm_min); 
CPreprocessing(T_vector &min_max_max, T_vector &min_max_min);  
CPreprocessing(T_vector &stdn_mean, T_vector &stdn_std, norm_technique NORM_MODE); 
```
Outputs:
```TXT
FQ	0	01:23:01.407	preprocessing test (EURUSD,H1)	Before MIN-MAX SCALER
ED	0	01:23:01.407	preprocessing test (EURUSD,H1)	[[10,100]
DS	0	01:23:01.407	preprocessing test (EURUSD,H1)	 [20,200]
GG	0	01:23:01.407	preprocessing test (EURUSD,H1)	 [30,300]]
NN	0	01:23:01.408	preprocessing test (EURUSD,H1)	After MIN-MAX SCALER
HG	0	01:23:01.408	preprocessing test (EURUSD,H1)	[[0,0]
OQ	0	01:23:01.408	preprocessing test (EURUSD,H1)	 [0.5,0.5]
RG	0	01:23:01.408	preprocessing test (EURUSD,H1)	 [1,1]]
```
Once the data is primarily normalized you can use the same instance of a class to keep on normalizing new, data so that they match with the primarily given matrix dimensions
```
    norm_x.Normalization(new_data);
    
    Print("new data normalized\n",new_data);
```
outputs:
```
CJ	0	01:27:23.090	preprocessing test (EURUSD,H1)	new data normalized
NI	0	01:27:23.090	preprocessing test (EURUSD,H1)	[1.5,1.5]
```

## Reverse Normalizing the Data
You can easily return the normalized data back to its original state
```MQL5
    norm_x.ReverseNormalization(data);
    
    Print("Reverse normalized\n",data);
```
Outputs:
```TXT
KK	0	01:30:45.979	preprocessing test (EURUSD,H1)	Reverse normalized
EQ	0	01:30:45.979	preprocessing test (EURUSD,H1)	[[10,100]
DF	0	01:30:45.979	preprocessing test (EURUSD,H1)	 [20,200]
GP	0	01:30:45.979	preprocessing test (EURUSD,H1)	 [30,300]]
```

## Why Normalize

- **Scale Independence**: Machine learning models, particularly those based on techniques like gradient descent, are sensitive to the scale of the input features. Features with larger scales can dominate the learning process, potentially making smaller-scaled features less influential. Normalizing the data ensures that all features have a similar scale, making it easier for the model to learn their relationships.

- **Faster Convergence**: Normalizing data can speed up the training process. When features are on different scales, it may require more iterations for the model to converge to an optimal solution. Normalization can help gradient-based optimization algorithms converge faster.

- **Improved Generalization**: Normalizing data can help the model generalize better to new, unseen data. When features are on different scales, the model might overfit the training data and perform poorly on unseen data. Normalization can help prevent overfitting and improve model generalization.

- **Better Interpretability**: Normalized data can make it easier to interpret the model's coefficients or feature importances. When features are on different scales, it becomes challenging to compare their contributions to the model's predictions.


![normalize meme](https://user-images.githubusercontent.com/65341461/220736769-9183b72b-f4e9-48f4-87ba-1c7f47aab80b.jpg)

## Label Encoder

Label encoder is a part of the preprocessing package, as it helps encode string values from a CSV file into integers and double values which are useful to machine learning algorithms
```MQL5
#include <MALE5\preprocessing.mqh>

CLabelEncoder label_encoder;
//+------------------------------------------------------------------+
//| Expert initialization function                                   |
//+------------------------------------------------------------------+
int OnInit()
  {
//---
   
   string data[] = {"B","A","a","c","Z"};
   
   Print("Encoded vector: ",label_encoder.encode(data));

   return(INIT_SUCCEEDED);
  }
```
**outputs**
```bash 
2023.12.07 09:31:56.637	Pandas-test (EURUSD,H1)	Encoded vector: [3,1,2,4,5]
```
This function encodes following the alphabetical order in string values example A > a
