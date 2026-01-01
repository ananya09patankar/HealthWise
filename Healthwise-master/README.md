# HealthWise |  A Machine Learning Based Web Application




![Pyhon 3.4](https://img.shields.io/badge/ide-Jupyter_notebook-blue.svg) ![Python](https://img.shields.io/badge/Language-Python-brightgreen.svg)  ![Frontend](https://img.shields.io/badge/Frontend-Bootstrap-purple.svg)  ![Frontend](https://img.shields.io/badge/Libraries-Streamlit-purple.svg)    ![Bootstrap](https://img.shields.io/badge/BaseEnvironment-AnacondaPrompt-brown.svg)   ![Bootstrap](https://img.shields.io/badge/Deployment-Github-yellow.svg)   ![Bootstrap](https://img.shields.io/badge/Debugging-LocalHost-blue.svg)  

## Table of Content
  * [Problem statment / Why this topic?](#Problem-statment)
  * [Flow Chart / Archeticture](#Flow-chart)
  * [Directory Tree](#directory-tree)
  * [Quick start](#Quick-start)
  * [Screenshots](#screenshots)
  * [Technical Aspect](#technical-aspect)
  * [Team](#team)
  * [License](#license)
  

  • This repository consists of files required to deploy an ___WEB PAGE___ created with ___HTML, CSS, BOOTSTRAP, ML, DL___ on ___github.io___ platform.
  
  
![Deep-Learning-vs-Machine-Learning](https://user-images.githubusercontent.com/62024355/120758532-95a9cc80-c52f-11eb-9e5f-2255cd9b8a6c.jpg)

  
## Problem Statment
The purpose of this project is to develop a comprehensive medical diagnosis system capable of predicting different diseases. By merging datasets for several diseases, we hope to uncover common traits such as elevated cholesterol, aberrant glucose levels, and other markers that will aid in the simultaneous identification of multiple conditions. In addition to these datasets, we will incorporate image-based data, such as skin disease images, to extend the system’s diagnostic capabilities. Our method will include feature engineering, combining medical records, and training machine learning models to predict the existence of many conditions from a single dataset. Unlike previous work, which often focuses on individual diseases in isolation, this project aims to identify common features across diseases and integrate them into a single, comprehensive system and apply multiple machine learning algorithms to identify best accuracy for the prediction system. 


## Why this Project?
The novelty of this system lies in its ability to streamline diagnoses and offer insights into concurrent illnesses which are common in patients with complex medical histories. This system aims to enhance personalized healthcare recommendations, making the system a comprehensive tool for both diagnostic and preventive care.
  
  
## Flow chart
Front-end UX/UI, Back-end Machine learning, Deep learning flow chart
  

![ml]()
  
  
  
  
## Directory Tree 
```
├── Pyhon notebooks code files
├── trained models.pkl file
├── static logos
├── Templates
│   ├── Home.html
│   ├── contact.html
│   ├── about us.html
│   ├── services.html
│   ├── css folder
│   ├── js folder
│   ├── images folder
│   └── fonts folder
│         ├── Common disease
│         ├── Diabetes
│         ├── PCOS Cancer
│         ├── Heart Disease
│         ├── Kidney Disease
│         ├── Stroke Disease
│         └── Skin
├── app.py
├── readme.md
├── runtime.txt
└── requirements.txt


```

  
  
  
## Quick start
  
**Step-1:** Download the files in the repository.<br>
**Step-2:** Get into the downloaded folder, open command prompt in that directory and install all the dependencies using following command<br>
```python
pip install -r requirements.txt
```
**Step-3:** After successfull installation of all the dependencies, run the following command<br>
```python
python app.py
```

```python
or
flask run
```
**Step-4:** Go to the __New command prompt__ of root folder, run the following commands in new cmd terminal<br> 
```
cd templates
index.html
```



  
## Screenshots


![g1]()
![g2]()
![g3]()
![g4]()
![g5]()
![g6]()
![g7]()
![Untitled]()
![Untitled1](g)
![2]()
![3]()
![7]()
  
  

## Technical aspect

This webapp was developed using Flask Web Framework. The models used to predict the diseases were trained on large Datasets. All the links for datasets and the python notebooks used for model creation are mentioned below in this readme. The webapp can predict following Diseases:
* Common Disease
* Diabetes
* PCOS
* Heart Disease
* Kidney Disease
* Stroke Disease
* Skin

__Models with their Accuracy of Prediction__

Disease | Type of Model | Accuracy
--- | --- | ---
Common Disease | Machine Learning Model | 98.25%
Diabetes | Machine Learning Model | 98.25%
PCOS | Machine Learning Model | 98.25%
Heart Disease | Machine Learning Model | 85.25%
Kidney Disease | Machine Learning Model | 99%
Stroke Disease | Machine Learning Model | 78%
Skin | Deep Learning Model(CNN) | 96%

__NOTE__
<br>
==> Python version 3.6.8 was used for the whole project.<br>

__Dataset Links__
All the datasets were used from kaggle.
* [Diabetes Dataset](https://www.kaggle.com/uciml/pima-indians-diabetes-database)
* [PCOS Dataset](https://www.kaggle.com/uciml/breast-cancer-wisconsin-data)
* [Heart Disease Dataset](https://www.kaggle.com/ronitf/heart-disease-uci)
* [Kidney Disease Dataset](https://www.kaggle.com/mansoordaku/ckdisease)
* [Stroke Disease](https://www.kaggle.com/iarunava/cell-images-for-detecting-malaria)
* [Skin Dataset](https://www.kaggle.com/paultimothymooney/chest-xray-pneumonia)

__Links for Python Notebooks used for model creation__
* [Common Disease Notebook](https://github.com/venugopalkadamba/Multi_Disease_Predictor/blob/master/Python%20Notebooks/Diabetes_Prediction.ipynb)
* [Diabetes Notebook](G27_Final_project_Code/G27_ALDAPROJECTFILES/EDA,PreprocessingandModeltraining/Healthwise_Diabetes_Prediction_updated.ipynb)
* [PCOS Cancer Notebook](https://github.com/venugopalkadamba/Multi_Disease_Predictor/blob/master/Python%20Notebooks/Cancer_Prediction.ipynb)
* [Heart Disease Notebook](https://github.com/venugopalkadamba/Multi_Disease_Predictor/blob/master/Python%20Notebooks/Heart_Disease_Prediction.ipynb)
* [Kidney Disease Notebook](https://github.com/venugopalkadamba/Multi_Disease_Predictor/blob/master/Python%20Notebooks/Kidney_Disease_Prediction.ipynb)
* [Stroke Disease Notebook](https://github.com/venugopalkadamba/Multi_Disease_Predictor/blob/master/Python%20Notebooks/Liver_Disease_Prediction.ipynb)
* [Skin Disease Notebook](https://github.com/venugopalkadamba/Multi_Disease_Predictor/blob/master/Python%20Notebooks/Liver_Disease_Prediction.ipynb)




## Team
![1622949162341]()



[Ananya Patankar (Data modeling, model integration, Front-end)]() <br> [Mili Jolly (Exploratory Data cleaning, Data gathering)]() 
<br>[Archismita Ghosh (Quality assurance, content writter)]()


__Special thanks to:__ Dr. Pankaj Telang 

## License
[![Apache license](https://img.shields.io/badge/license-apache-blue?style=for-the-badge&logo=appveyor)](http://www.apache.org/licenses/LICENSE-2.0e)

Copyright 2021 Ananya | Mili | Archi

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
