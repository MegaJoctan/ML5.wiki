Creating a Logistic Regression Model Instance

Now since the logistic regression is just a linear regression model with a threshold added the Class(es) instance of this model is the same as the [Linear regression Model](https://github.com/MegaJoctan/MALE5/wiki/Linear-Regression) 

```MQL5
   public:
      CLogisticRegression::CLogisticRegression(matrix &x_matrix, vector &y_vector);
      CLogisticRegression(matrix<double> &x_matrix,vector &y_vector, scaler NORM_ENUM, double Lr, uint iters = 1000);
      CLogisticRegression(matrix &x_matrix,vector &y_vector, vector &coeff_vector);    
```

> Let's see how one can use this class to make a trading decision.

