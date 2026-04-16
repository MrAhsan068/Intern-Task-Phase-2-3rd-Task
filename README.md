              
                INTERN TASK PHASE 2
                  
                     TASK 2

            AUTHOR : AHSAN MAJEED

     TITTLE :  Multimodal ML – Housing Price Prediction Using Images + Tabular


    * Objective of the Task
 The primary goal is to build a Hybrid Neural Network that predicts the market value of a house. Instead of relying only on numbers (like square footage), the model looks at both the "specs" of the house (tabular data) and the "visuals" of the house (images) to estimate its price more accurately.

    *Methodology / Approach

 The code uses a dual-branch architecture to process different types of data simultaneously:

   *Data Preparation: 
                     The code simulates two types of data:

   *Tabular Data:
                 Numerical features like Area, Rooms, and Age, which are standardized using StandardScaler.

   *Image Data:
               64x64 pixel color photos of houses.

   *The Image Branch (CNN):
                           A Convolutional Neural Network processes the images. It uses layers like Conv2D and MaxPooling2D to extract visual features, such as the condition of the exterior or architectural style.

   *The Tabular Branch (MLP):
                             A simple Multi-Layer Perceptron (Dense layers) processes the numerical data.

   *Model Fusion (Concatenation):
                                 The outputs from both the CNN and the MLP branches are merged (concatenated) into a single layer. This allows the final part of the model to "see" both the pictures and the data at the same time before making a final price prediction.

         Training: The model is compiled using the Adam optimizer and trained for 10 epochs.

  * Key Results or Observations

  *Multi-modal Advantage:
                         By merging images and text, the model captures a fuller picture of the property. For example, two houses might have the same square footage, but a "nicer-looking" house in the photo can be predicted at a higher price.

  *Error Measurement: 
                     The performance is evaluated using two critical metrics:

  *MAE (Mean Absolute Error): 
                             Shows the average dollar amount the model is off by.

  *RMSE (Root Mean Squared Error):
                                  This metric is more sensitive to large mistakes, helping developers see if the model is failing badly on certain expensive properties.

  *Efficiency:
              Using Input layers and the Functional API of Keras makes the code flexible, allowing for complex architectures that handle multiple inputs effortlessly.