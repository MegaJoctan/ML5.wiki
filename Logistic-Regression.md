**Creating a Logistic Regression Model Instance**

Now since the logistic regression is just a linear regression model with a threshold added; The Class instance of this model differs slightly from those of [Linear regression Model](https://github.com/MegaJoctan/MALE5/wiki/Linear-Regression) 

```MQL5
   public:
      CLogisticRegression::CLogisticRegression(matrix &x_matrix, vector &y_vector); //LOGISTIC REGRESSION BY Least squares
      CLogisticRegression(matrix<double> &x_matrix,vector &y_vector, double Lr, uint iters = 1000); //LOGISTIC REGRESSION BY Gradient descent
```

> Let's see how one can use this class to make a trading decision.

# Initializing the model

```MQL5
#include <MALE5\Logistic Regression\Logistic Regression.mqh>
#include <MALE5\matrix_utils.mqh>
#include <MALE5\metrics.mqh>
#include <MALE5\preprocessing.mqh>

CLogisticRegression *Log_reg;
CMatrixutils matrix_utils;
CMetrics metrics;
CPreprocessing pre_processing;

#define  TRAIN_BARS 1000 //The total number of bars we want to train our model

input int rsi_period = 13;


matrix xtrain(TRAIN_BARS,1); //1000 rows 1 column matrix
vector ytrain(TRAIN_BARS);   //1000 size vector

double rsi_buff[];
vector rsi_buff_v(TRAIN_BARS);
int rsi_handle;
```
`xtrain` matrix has one column because I will be using only a single independent variable which is Rsi in this case

# On the Init Function | Collecting data and Training the Model

```MQL5
int OnInit()
  {
//-- collecting the data
   
   rsi_handle = iRSI(Symbol(),PERIOD_CURRENT,rsi_period,PRICE_CLOSE);
   CopyBuffer(rsi_handle,0,0,TRAIN_BARS,rsi_buff); //get rsi values
   
   rsi_buff_v = matrix_utils.ArrayToVector(rsi_buff); //store the rsi values to a vector
   
   xtrain.Col(rsi_buff_v,0); //store that vector into a first and only column in the x matrix
   
   vector y_close(TRAIN_BARS), y_open(TRAIN_BARS);
   
   y_close.CopyRates(Symbol(),PERIOD_CURRENT,COPY_RATES_CLOSE,0,TRAIN_BARS); //copy the closing prices into a y vector 
   y_open.CopyRates(Symbol(),PERIOD_CURRENT,COPY_RATES_OPEN,0,TRAIN_BARS);
   
   
   //putting labels for the target variable
      
   for (ulong i=0; i<TRAIN_BARS; i++)
      {
        if (y_close[i] > y_open[i]) //bullish = 1
          ytrain[i] = 1;
        else 
          ytrain[i] = 0;
      }   
   
//---  
   
   Comment("Corr Coeff---> ",rsi_buff_v.CorrCoef(y_close));
   
   Log_reg = new CLogisticRegression(xtrain,ytrain); //Train the Linear model
   
   vector train_pred = Log_reg.LogregModelPred(xtrain);
   
   vector classes = {0,1};  
    
//---
   return(INIT_SUCCEEDED);
  }
```
# Evaluating the Logistic Regression Model 

Since Logistic Regression is used to classify data by providing discrete/binary outputs of 1 and 0, The metric that is suitable to Measure its accuracy is the Confusion Matrix, 

```MQL5    
   double accuracy = metrics.confusion_matrix(ytrain,train_pred,classes,true);
   
   Print("Trained model Accuracy ",accuracy);
```
OUTPUTS:

![bandicam 2023-02-04 13-07-38-013](https://user-images.githubusercontent.com/65341461/216761264-9cb202c1-4bba-4205-bbfb-b3fe9ddaf2d4.png)

# Using the Model to make Real-time predictions

Using the logistic model to make predictions inside the `Ontick` is simple but there is one crucial step that needs to be done, that is, Normalizing the data using the [Standardization technique](https://en.wikipedia.org/wiki/Standardization) from a **Pre-processing class** That's why I had to include the library at the beginning.

```MQL5
#include <MALE5\preprocessing.mqh>
CPreprocessing pre_processing;
```

**So here is what is on the Main Function**

```MQL5
void OnTick()
 {
   ArraySetAsSeries(rsi_buff,true);
   CopyBuffer(rsi_handle,0,0,TRAIN_BARS,rsi_buff); //get rsi values

    
    rsi_buff_v = matrix_utils.ArrayToVector(rsi_buff);
    
    xtrain.Row(rsi_buff_v, 0);
    
    pre_processing.Standardization(xtrain);

    
    int signal = (int)Log_reg.LogregModelPred(xtrain.Row(0)); //predict the next price using the CURRENT/RECENT RSI INDICATOR READINGS/VALUE
    
    if (signal==0)
      {
       //Open a sell trade
      }
    else
      { 
       //Open a buy trade
      }
 }
```
> The Process of collecting all the data `CopyBuffer(rsi_handle,0,0,TRAIN_BARS,rsi_buff);` then Normalizing the entire independent variable matrix `pre_processing.Standardization(xtrain);` comes with a high computational price, performing this operation on every tick may cause your program to be super slow when you have big datasets. Performing this operation on the opening of a [new Bar](https://www.mql5.com/en/articles/159) is one of the wise things you can do.








