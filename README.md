# EPQ - Investigating Bias Within Artificial Intelligence Models

## Introduction
This independent research project was completed as part of my Extended Project Qualification (EPQ) alongside my BTEC Extended Diploma in Information Technology.
The project investigates how bias can be introduced into artificial intelligence and machine learning models, exploring its impact on accuracy, reliability and fairness through secondary research and practical experimentation.

## Why I Chose My Topic
I initially chose to investigate artificial intelligence due to my growing interest in the technology and its increasing use across different industries.
During the early stages of my project, I recognised that artificial intelligence was too broad a subject to investigate effectively within the available timeframe. I therefore decided to narrow my research to focus specifically on bias within artificial intelligence models.
This allowed me to explore the subject in greater depth, investigate the factors influencing model predictions and develop a greater understanding of the importance of accuracy, reliability and fairness within AI systems.

## Research Question

**To what extent can bias in artificial intelligence influence the accuracy and fairness of AI systems?**

This question allowed me to investigate how training data, algorithms and human decisions can introduce bias into AI models, while considering the wider impact on society.

## My Approach 
- Researched how artificial intelligence and machine learning models are trained.
- Investigated different types of bias and how they can be introduced into machine learning models.
- Evaluated information from multiple sources and compared research findings.
- Designed and conducted two practical experiments using independently created datasets.
- Analysed model predictions and confidence scores to investigate the effects of bias.
- Produced a magazine article presenting my research, experiments and findings.
- Delivered a presentation outlining my project, findings and personal development.

## Key Findings 
- The quality and representation of training data can significantly influence model performance.
- Biased or unrepresentative datasets can produce inaccurate or unfair predictions.
- Human decisions during data collection, labelling and model development can introduce bias.
- High overall accuracy does not necessarily guarantee fairness across different groups.
- Reducing bias requires representative datasets, appropriate evaluation methods and ongoing testing.

  ## Skills developed
  
  ### Research
- Identifying credible and reliable sources
- Evaluating the quality and relevance of information
- Comparing research findings and alternative perspectives

### Technical Knowledge
- Artificial intelligence and machine learning fundamentals
- Training data and model predictions
- Dataset creation and manipulation
- Understanding AI bias and ethical considerations

### Analytical Skills
- Interpreting technical information
- Identifying patterns and trends within data
- Conducting practical experiments
- Drawing evidence-based conclusions

### Communication
- Explaining complex technical concepts to a non-technical audience
- Presenting research findings effectively
- Producing informative written and visual content

### Project Management
- Independent learning and research
- Time management and deadline management
- Planning and organising practical experiments
- Managing the scope of a research project

## Practical Experiments 
To support my secondary research, I conducted two practical experiments using self-created datasets to investigate how bias within training data can influence the accuracy and reliability of machine learning models.

These experiments allowed me to apply my theoretical understanding of artificial intelligence and observe the effects of biased datasets in a controlled environment.

### Experiment 1
#### Objective

To investigate how a lack of diversity within a training dataset can influence an image classification model's predictions.

#### Method
- Created a dataset containing 21 images of red apples and 21 images of green limes.
- Labelled the images according to their respective categories.
- Trained an image classification model using the dataset.
- Tested the model using images of red apples, green limes and green apples.
- Analysed the predictions and confidence scores produced by the model.
#### Results
Test image	Model prediction	Confidence	Result
Red apple	Apple	100%	Correct
Green lime	Lime	100%	Correct
Green apple	Lime	100%	Incorrect


#### Conclusion
Despite the dataset containing an equal number of images for each category, the lack of colour diversity appeared to influence the model's predictions. The model incorrectly classified a green apple as a lime with 100% confidence, suggesting that it had become overly reliant on colour when distinguishing between the two categories.

This demonstrated that a numerically balanced dataset is not necessarily representative and that high prediction confidence does not guarantee accuracy.

### Experiment 2
#### Objective

To investigate whether a lack of diversity within a training dataset could influence a machine learning model's ability to distinguish between different dog breeds.

#### Method
- Created a dataset containing images of Golden Retrievers and Chihuahuas.
- Labelled the images according to their respective breeds.
- Trained an image classification model using the dataset.
- Tested the model using additional images of both breeds with varying physical characteristics.
- Analysed the predictions and confidence scores produced by the model.
#### Results

I'd include another results table similar to Experiment 1, using your actual predictions and confidence scores.

#### Conclusion
This experiment further explored how limited variation within training datasets can affect a machine learning model's ability to generalise to unfamiliar images. It highlighted the importance of including a diverse range of physical characteristics within each category to improve the reliability of predictions.

## Future Improvements 
- Conduct experiments using larger and more representative datasets.
- Investigate additional types of artificial intelligence bias.
- Compare the performance of different machine learning models.
- Explore techniques for detecting and reducing algorithmic bias.
- Develop Python-based experiments to evaluate model fairness.

