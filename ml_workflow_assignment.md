# Dataset
|     Column	                         |                                 Description                                  |
|--------------------------------------|------------------------------------------------------------------------------|
|  customer_id	                       |     Unique customer identifier                                               |
|  order_count_last_90d	               |     Number of orders placed in the last 90 days                              |
|  avg_order_value	                   |     Average order value in INR                                               |
|  days_since_last_order	             |     Days elapsed since the customer's most recent order                      |
|  repeat_purchase_flag	               |     1 if the customer made a repeat purchase within 30 days, 0 otherwise     |
|  discount_used_on_repeat_order	     |     Discount applied on the repeat purchase order                            |

# Task 1
Identify which column in the dataset is the label, and which column, if included as a feature, would introduce data leakage. 
For each, write one sentence justifying your choice.

# Answer
Label : repeat_purchase_flag

Justification: This column has the Binary value yes or no encrypted in scalar values, whether the customer will repeat purchase within 30 days or not.

Data Leaky : discount_used_on_repeat_order

Justification : This column is the data leakage column which might confuse the model, the discount offer can has more other restrictions like only applicable for the first time repurchase and not for the other times, may be the discount is not applicable to certain products or this offer might also be removed.

# Task 2
Your manager skips straight to training a gradient boosting model. Suggest two steps from the complete ML workflow that should have been completed first, 
and briefly explain why each step matters before jumping to a complex model.

# Answer
Steps to be completed before training the model according to the ML workflow is as follows.

    - Frame
    
        Understand the problem and check whether it is a classification or regression problem.
        
    - Audit 
    
        collect data, do data analysis, check the PII of the collected data.
        
    - Features
    
        Decide which columns are necessary to predict and which will cause data leakage for the model.
        
    - Split
    
        Split the data set into three parts, training 70%, testing 15%, validation 15%.
        
    - Baselines
    
        Do a simplest prediction using the dummy baseline models availabel or by ourselves.
        
    - Train
    
        Now train the model with the splitted dataset using the training data alone.
        
    - Iterate
    
        Do fine tuning to improve the prediction accuracy of the model.
        
    - Evaluate
    
        Test the model using the testing data to validate the model learning.
        
