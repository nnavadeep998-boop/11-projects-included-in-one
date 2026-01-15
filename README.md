# 11-projects-included-in-one

1.Predicting airfare prices:  This project predicts airfare ticket prices based on different features such as airline, source, destination, number of stops, and journey date.
Machine Learning models are used to learn patterns from historical flight data and estimate ticket prices for new inputs.

Objective:
Predict flight ticket prices
Understand how flight features affect pricing
Practice data preprocessing and regression models

datasets used:

| Column Name   | Description                    |
| ------------- | ------------------------------ |
| Airline       | Name of the airline            |
| Source        | Departure city                 |
| Destination   | Arrival city                   |
| Total_Stops   | Number of stops                |
| Journey_Day   | Day of journey                 |
| Journey_Month | Month of journey               |
| Duration      | Total flight duration          |
| Price         | Ticket price (Target variable) |


Machine Learning Model Used:
Linear Regression (can also use Random Forest or Decision Tree)


Libraries Used:
numpy
pandas
matplotlib
seaborn
scikit-learn




2.Face mask detection system:This project detects whether a person is wearing a face mask or not using image data.
It uses Computer Vision and Machine Learning techniques to classify images into:
Mask
No Mask
This system can be used in public places, offices, airports, and hospitals.


Objective:
Detect face mask in images
Classify masked and unmasked faces
Understand image-based ML workflow


Dataset:
dataset/
│
├── with_mask/
│   ├── img1.jpg
│   ├── img2.jpg
│
├── without_mask/
│   ├── img1.jpg
│   ├── img2.jpg
Each folder contains face images:
with_mask → Person wearing mask
without_mask → Person without mask


Model Used:
Logistic Regression / CNN
Face detection using OpenCV Haar Cascade

Libraries Used:
numpy
pandas
opencv-python
matplotlib
scikit-learn
tensorflow
keras





3.Predicting student pass or fail:This project predicts whether a student will Pass or Fail based on academic and personal factors such as study hours, attendance, internal marks, and previous scores.
It uses Machine Learning classification algorithms to make predictions.


Objective
Predict student academic outcome (Pass / Fail)
Identify factors affecting student performance
Learn classification techniques

Dataset:
| Column Name    | Description               |
| -------------- | ------------------------- |
| Study_Hours    | Hours studied per day     |
| Attendance     | Attendance percentage     |
| Internal_Marks | Internal assessment marks |
| Previous_Score | Previous exam score       |
| Result         | Pass (1) / Fail (0)       |


Machine Learning Model Used:
Logistic Regression
(Can also use Decision Tree / Random Forest)


Libraries Used:
numpy
pandas
matplotlib
seaborn
scikit-learn





4.mobile phone prediction:This project predicts the price range of a mobile phone based on its specifications such as RAM, internal storage, battery power, camera quality, and screen size.
Machine Learning classification algorithms are used to classify mobiles into different price categories.


Objective:
Predict mobile phone price range
Understand how phone features affect price
Practice classification models


Dataset:
| Column Name   | Description            |
| ------------- | ---------------------- |
| Battery_Power | Battery capacity (mAh) |
| RAM           | RAM size (MB)          |
| Storage       | Internal storage (GB)  |
| Camera        | Camera quality (MP)    |
| Screen_Size   | Screen size (inches)   |
| Price_Range   | Price category (0–3)   |


Machine Learning Model Used:
Logistic Regression
(Can also use Random Forest / KNN)


Libraries Used:
numpy
pandas
matplotlib
seaborn
scikit-learn






5.predicting crop water requirement:This project predicts the water requirement of crops based on environmental and soil factors such as temperature, rainfall, humidity, soil moisture, and crop type.
The system helps farmers use water efficiently and supports smart irrigation systems.


Objective:
Predict crop water requirement
Reduce water wastage
Support smart agriculture decisions


Dataset:
| Column Name    | Description                 |
| -------------- | --------------------------- |
| Temperature    | Temperature (°C)            |
| Rainfall       | Rainfall (mm)               |
| Humidity       | Humidity (%)                |
| Soil_Moisture  | Soil moisture (%)           |
| Crop_Type      | Type of crop                |
| Water_Required | Water required (liters/day) |


Machine Learning Model Used:
Linear Regression
(Can also use Random Forest Regressor)

Libraries Used:
numpy
pandas
matplotlib
seaborn
scikit-learn






6.prediction of project cost estimation:This project predicts the estimated cost of a project based on factors such as project duration, team size, material cost, labor cost, and project complexity.
It helps organizations in budget planning, cost control, and decision making.


Objective:
Predict total project cost
Support budgeting and financial planning
Reduce cost overruns


Dataset:
| Column Name      | Description                          |
| ---------------- | ------------------------------------ |
| Project_Duration | Project duration (months)            |
| Team_Size        | Number of team members               |
| Material_Cost    | Material cost (₹)                    |
| Labor_Cost       | Labor cost (₹)                       |
| Complexity_Level | Project complexity (Low/Medium/High) |
| Total_Cost       | Estimated project cost (₹)           |


Machine Learning Model Used:
Linear Regression
(Can also use Random Forest Regressor)


Libraries Used:
numpy
pandas
matplotlib
seaborn
scikit-learn






7.image based plant disease classification:This project detects and classifies plant leaf diseases from images using Computer Vision and Machine Learning techniques.
It helps farmers and agricultural experts identify plant diseases early and take preventive action.

Objective:
Classify plant leaf diseases from images
Reduce crop loss by early detection
Apply image processing and ML concepts

Dataset:
dataset/
│
├── Healthy/
│   ├── img1.jpg
│   ├── img2.jpg
│
├── Leaf_Blight/
│   ├── img1.jpg
│   ├── img2.jpg
│
├── Leaf_Spot/
│   ├── img1.jpg
│   ├── img2.jpg


Machine Learning Model Used:
Convolutional Neural Network (CNN)
Image preprocessing using OpenCV

Libraries Used:
numpy
pandas
opencv-python
matplotlib
tensorflow
keras
scikit-learn







8.predicting fuel consumption:This project predicts the fuel consumption of a vehicle based on features such as engine size, vehicle weight, mileage, horsepower, and speed.
It helps in vehicle efficiency analysis, cost estimation, and eco-friendly driving decisions.

Objective:
Predict fuel consumption (km/l or mpg)
Analyze factors affecting fuel efficiency
Apply regression techniques

Dataset:
| Column Name      | Description             |
| ---------------- | ----------------------- |
| Engine_Size      | Engine size (cc)        |
| Weight           | Vehicle weight (kg)     |
| Mileage          | Distance covered (km)   |
| Horsepower       | Engine power (HP)       |
| Speed            | Average speed (km/h)    |
| Fuel_Consumption | Fuel consumption (km/l) |



Machine Learning Model Used:
Linear Regression
(Can also use Random Forest Regressor)


Libraries Used:
numpy
pandas
matplotlib
seaborn
scikit-learn







9.number detection:This project detects and classifies handwritten numbers (0–9) from images using Machine Learning and Computer Vision techniques.
It is commonly used in digit recognition systems, postal code reading, bank cheque processing, and form automation.

Objective:
Recognize handwritten digits (0–9)
Apply image classification techniques
Understand digit recognition workflow


Dataset:
| Detail       | Value          |
| ------------ | -------------- |
| Total Images | 70,000         |
| Image Size   | 28 × 28 pixels |
| Classes      | Digits 0–9     |


Machine Learning Model Used:
Convolutional Neural Network (CNN)
(Can also use Logistic Regression for basic version)

Libraries Used:
numpy
pandas
matplotlib
tensorflow
keras
scikit-learn







10.detection of sleeping and non sleeping:This project detects whether a person is Sleeping or Not Sleeping using computer vision and machine learning techniques.
It analyzes eye state (open/closed) from images or video frames and is useful for driver drowsiness detection and safety systems.

Objective:
Detect sleeping vs non-sleeping state
Prevent accidents caused by drowsiness
Apply real-time face and eye detection


Dataset:
dataset/
│
├── Sleeping/
│   ├── img1.jpg
│   ├── img2.jpg
│
├── Not_Sleeping/
│   ├── img1.jpg
│   ├── img2.jpg


Machine Learning Model Used:
Convolutional Neural Network (CNN)
Face & eye detection using OpenCV Haar Cascade

Libraries Used:
numpy
pandas
opencv-python
matplotlib
tensorflow
keras
scikit-learn








11.uploading an photo whether it is male or female:This project predicts whether a person in an uploaded photo is Male or Female using Computer Vision and Machine Learning techniques.
It detects the face from the image and then classifies the gender based on facial features.


Objective:
Detect gender from an uploaded image
Learn face detection and image classification
Apply ML/CNN concepts in real-world images


Dataset:
dataset/
│
├── Male/
│   ├── img1.jpg
│   ├── img2.jpg
│
├── Female/
│   ├── img1.jpg
│   ├── img2.jpg


Machine Learning Model Used:
Convolutional Neural Network (CNN)
Face detection using OpenCV Haar Cascade

Libraries Used:
numpy
pandas
opencv-python
matplotlib
tensorflow
keras
scikit-learn


