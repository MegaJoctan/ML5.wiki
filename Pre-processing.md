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