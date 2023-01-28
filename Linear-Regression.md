# Creating a LR model instance

Let's say you want to create a trading robot/An expert Advisor. The first step would be to import the Linear Regression Library.

![directory](https://user-images.githubusercontent.com/65341461/215279563-8f9b8216-fde8-4751-86a7-f48aab6e2720.png)

`#include <MALE5\Linear Regression\Linear Regression.mqh>`

Then next you want to call one among the three class constructors of the Linear Regression class which are;

```MQL5
CLinearRegression(matrix &x_matrix, vector &y_vector); //Least squares estimator
CLinearRegression(matrix<double> &x_matrix(matrix<double> &x_matrix,vector &y_vector, scaler NORM_ENUM, double Lr, uint iters = 1000); //Lr by Gradient descent
CLinearRegression(matrix &x_matrix,vector &y_vector, vector &coeff_vector);
```

In the library there are two most popular ways to train a linear regression model;
* [Least Squares](https://www.mql5.com/en/articles/10928) - `CLinearRegression(matrix &x_matrix, vector &y_vector);`
* [Gradient Descent](https://www.mql5.com/en/articles/11200) - `CLinearRegression(matrix<double> &x_matrix(matrix<double> &x_matrix,vector &y_vector, scaler NORM_ENUM, double Lr, uint iters = 1000);`

Each of the methods will help you attain your goal of training the model, even though it is important that one understands what each method trains the model and how they operate as they may lead to slightly different outcomes. Once you've initiated the class the rest is the same, below processes follow.

# Linear Regression by Least Square Method.

This is the most popular way of finding the coefficients of a linear regression model, here is how to do it. I will be using the Rsi indicator to train the linear regression model to predict the current symbol price movement.

```MQL5
#include <MALE5\Linear Regression\Linear Regression.mqh>
#include <MALE5\matrix_utils.mqh>

CLinearRegression *Linear_reg;
CMatrixutils matrix_utils;

#define  TRAIN_BARS 1000 //The total number of bars we want to train our model

input int rsi_period = 13;


matrix xtrain(TRAIN_BARS,1); //1000 rows 1 column matrix
vector ytrain(TRAIN_BARS);   //1000 size vector

double rsi_buff[];
int rsi_handle;
//+------------------------------------------------------------------+
//| Expert initialization function                                   |
//+------------------------------------------------------------------+
int OnInit()
  {
//-- collecting the data

   
   
   rsi_handle = iRSI(Symbol(),PERIOD_CURRENT,rsi_period,PRICE_CLOSE);
   CopyBuffer(rsi_handle,0,0,TRAIN_BARS,rsi_buff); //get rsi values
   
   vector v = matrix_utils.ArrayToVector(rsi_buff); //store the rsi values to a vector
   
   xtrain.Col(v,0); //store that vector into a first and only column in the x matrix
   
   ytrain.CopyRates(Symbol(),PERIOD_CURRENT,COPY_RATES_CLOSE,0,TRAIN_BARS); //copy the closing prices into a y vector 
   
//--- 
   
   Linear_reg = new CLinearRegression(xtrain,ytrain); //Train the Linear model
   
   Print("Trained model coefficients\n",Linear_reg.Betas); 
    
//---
   return(INIT_SUCCEEDED);
  }

```
![bandicam 2023-01-28 20-51-03-579](https://user-images.githubusercontent.com/65341461/215283216-6a9bc531-8b3e-48da-8fba-f9cfec06af8d.png)

# Evaluating the LR model

Now that you have trained the model you can use the Metrics Class to evaluate how good your model is by checking the accuracy.

```MQL5
//--- Still on the Init function

   vector train_pred = Linear_reg.LRModelPred(xtrain);
   
   double accuracy = metrics.r_squared(ytrain,train_pred);
   
   Print("Trained model Accuracy ",accuracy);

```
![accuracy](https://user-images.githubusercontent.com/65341461/215283837-fd20bffb-c5b3-4b6d-ac99-fdd475c60b43.png)

# Making Real-time predictions of the market using the Trained model

```MQL5
void OnTick()
  {
//---

   CopyBuffer(rsi_handle,0,0,TRAIN_BARS,rsi_buff); //get rsi values
    
    MqlTick ticks;
    SymbolInfoTick(Symbol(),ticks);
    
    int signal =-1;
    
    vector v= {rsi_buff[0]}; //predictors vector | rsi indicator in this case
    
    double pred = Linear_reg.LRModelPred(v); //predict the next price using the rsi indicator
    
    if (pred >= ticks.ask) //lr model predicted price will go up than the current price
      signal = 1; //buy signal
    else
      signal = 0; //sell signal
      
  }
```

**Don't forget to delete the class object**
```MQL5
void OnDeinit(const int reason)
  {
//---
      delete (Linear_reg); //Delete the object
  }
```





