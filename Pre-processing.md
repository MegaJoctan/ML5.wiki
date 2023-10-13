## Pre-Processing library
This library contains techniques to normalize and reverse-normalize the given datasets in a matrix form. This library is a short one and contains only three normalization techniques which are 

* Min-Max Sclaer
* Mean Normalization
* Standardization/ Z-score Normalization

To get started you need to import the Library and give it the type of data you are working with;
```MQL5
#include <MALE5\preprocessing.mqh>
CPreprocessing<vector, matrix> *norm_x;
```

## Instantiating Preprocessing Class
The preprocessing class could be Instantiated using one of the following;
- `CPreprocessing<vector, matrix> *norm_x;`  For working with [double](https://www.mql5.com/en/docs/basis/types/double) values available in both vectors and matrices

- `CPreprocessing<vectorf, matrixf> *norm_x;`  For working with [float](https://www.mql5.com/en/docs/basis/types/double) values available in both vectors and matrices

- `CPreprocessing<vectorc, matrixc> *norm_x;` For working with [complex](https://www.mql5.com/en/docs/basis/types/complex) values available in both vectors and matrices

## 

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

## Using the Pre-processing library

```MQL5
#include <MALE5\preprocessing.mqh>;

CPreprocessing  *normalize_x;
CPreprocessing  *normalize_y;
```
It is very important that the class is called differently because each class needs to retain all the information on how the data was normalized such as the data mean, std, max, and min _depending on the method that was used_, this information is then used to reverse normalize the data, in simple words to return the data to where it was before normalization.
```MQL5   
int OnInit()
  {
//---
   
   matrix x = {{1,10}, 
               {2,20},  
               {3,30},
               {4,40},
               {5,50}};
               
   matrix y = {{100},
               {200},
               {300},
               {400},
               {500}};
  

   normalize_x = new CPreprocessing(x, NORM_MIN_MAX_SCALER);
   normalize_y = new CPreprocessing(y, NORM_MIN_MAX_SCALER);
   
   Print("Normalized x\n",x,"\nNOrmalized y\n",y);
  
//---

   return(INIT_SUCCEEDED);
  }
```
Outputs:
```
CS	0	22:08:33.992	DB CHECK (EURUSD,H1)	Normalized x
CS	0	22:08:33.992	DB CHECK (EURUSD,H1)	[[0,0]
CS	0	22:08:33.992	DB CHECK (EURUSD,H1)	 [0.25,0.25]
CS	0	22:08:33.992	DB CHECK (EURUSD,H1)	 [0.5,0.5]
CS	0	22:08:33.992	DB CHECK (EURUSD,H1)	 [0.75,0.75]
CS	0	22:08:33.992	DB CHECK (EURUSD,H1)	 [1,1]]
CS	0	22:08:33.992	DB CHECK (EURUSD,H1)	NOrmalized y
CS	0	22:08:33.992	DB CHECK (EURUSD,H1)	[[0]
CS	0	22:08:33.992	DB CHECK (EURUSD,H1)	 [0.25]
CS	0	22:08:33.992	DB CHECK (EURUSD,H1)	 [0.5]
CS	0	22:08:33.992	DB CHECK (EURUSD,H1)	 [0.75]
CS	0	22:08:33.992	DB CHECK (EURUSD,H1)	 [1]]
```
## Calling the Class Constructor
When calling this constructor you need to give it the normalization technique you want it to perform on your dataset 

` CPreprocessing(matrix &matrix_, norm_technique NORM_MODE); `

The NORM_MODE can be one among these three
```
enum norm_technique
 {
   NORM_MIN_MAX_SCALER, //Min max scaler
   NORM_MEAN_NORM, //Mean normalization
   NORM_STANDARDIZATION, //Standardization
   NORM_NONE //Do not normalize | nothing will take place.
 }; 
```
## Reverse Normalize the Scaled data
Here is how you can reverse normalize the data that has been scaled down because most of the time during training you need to normalize the data but you won't be using this data normalized data to make real-time predictions on the market.
```MQL5
   normalize_x.ReverseNormalization(x);
   normalize_y.ReverseNormalization(y);
  
   Print("Reverse Normalized x\n",x,"\ny\n",y);
```
Output:
```
CS	0	22:16:19.845	DB CHECK (EURUSD,H1)	Reverse Normalized x
CS	0	22:16:19.845	DB CHECK (EURUSD,H1)	[[1,10]
CS	0	22:16:19.845	DB CHECK (EURUSD,H1)	 [2,20]
CS	0	22:16:19.845	DB CHECK (EURUSD,H1)	 [3,30]
CS	0	22:16:19.845	DB CHECK (EURUSD,H1)	 [4,40]
CS	0	22:16:19.845	DB CHECK (EURUSD,H1)	 [5,50]]
CS	0	22:16:19.845	DB CHECK (EURUSD,H1)	y
CS	0	22:16:19.845	DB CHECK (EURUSD,H1)	[[100]
CS	0	22:16:19.845	DB CHECK (EURUSD,H1)	 [200]
CS	0	22:16:19.845	DB CHECK (EURUSD,H1)	 [300]
CS	0	22:16:19.845	DB CHECK (EURUSD,H1)	 [400]
CS	0	22:16:19.845	DB CHECK (EURUSD,H1)	 [500]]
```
![normalize meme](https://user-images.githubusercontent.com/65341461/220736769-9183b72b-f4e9-48f4-87ba-1c7f47aab80b.jpg)

