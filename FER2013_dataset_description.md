---
jupyter:
  jupytext:
    formats: ipynb,md
    text_representation:
      extension: .md
      format_name: markdown
      format_version: '1.3'
      jupytext_version: 1.17.3
  kernelspec:
    display_name: Python 3 (ipykernel)
    language: python
    name: python3
---

# Facial Emotion Recognition using FER2013 Dataset
**Dataset:** FER2013 (Kaggle: *Challenges in Representation Learning: Facial Expression Recognition Challenge*, 2013)  
**Task:** Multiclass Facial Emotion Recognition (7 classes)




Understanding human emotions plays a central role in effective communication, social interaction, and decision-making. Facial expressions are one of the most important non-verbal channels through which emotions are conveyed, often providing cues that are faster and more informative than spoken language alone. Psychological research has shown that a small set of basic emotions—such as happiness, sadness, anger, fear, surprise, and disgust—are expressed in broadly consistent ways across cultures, forming a key theoretical foundation for automatic facial emotion recognition systems (Ekman, 1992).

From a technological perspective, facial emotion recognition (FER) has become an important application area for machine learning and computer vision due to its wide range of potential real-world uses. These include human–computer interaction, where systems can adapt their behaviour based on user affect; mental health and wellbeing, where emotional cues may support the early detection of stress, depression, or anxiety; education, where learner engagement can be monitored; and assistive technologies, particularly for individuals with communication difficulties (Pantic and Rothkrantz, 2002).

Despite its potential, FER remains a challenging problem due to variations in lighting, pose, occlusion, identity, and cultural expression, as well as the inherent ambiguity and context-dependence of emotional states (Li & Deng, 2020). For these reasons, FER provides both strong practical motivation and significant educational value, making it a suitable and meaningful application for studying convolutional neural networks within this module.



## Dataset Description (FER2013)

FER2013 is a classic benchmark dataset released for Kaggle’s **“Challenges in Representation Learning: Facial Expression Recognition Challenge”** (2013).  
It contains grayscale facial images captured under varied, real-world conditions.

**Key characteristics**
- **35,887** grayscale images
- **48 × 48** resolution
- **7 emotion classes**:
  - Angry, Disgust, Fear, Happy, Sad, Surprise, Neutral

While facial emotion recognition is an important and impactful application, it is equally important to recognise that there is a natural performance ceiling on datasets such as FER2013. The images are low resolution (48×48 pixels), captured under uncontrolled, in-the-wild conditions, and contain significant label noise and ambiguity. Emotional expressions are not discrete or universally expressed; the same facial configuration may correspond to different internal emotional states depending on context, culture, and individual differences. As a result, even human annotators do not always agree on the correct label, which places an upper bound on achievable model accuracy (Barrett et al., 2011; Martinez, 2019).

**Main known challenges with FER2013 dataset**
- Low resolution and image noise
- Ambiguous expressions and noisy labels
- Class imbalance (notably *Disgust* is rare)
- In-the-wild variation (pose, illumination, occlusion)

**Benchmarking note**

Because of these limitations, very high accuracy is unrealistic on FER2013.  In the original Kaggle FER2013 challenge, where top-performing systems—using carefully engineered features and later deep learning models—achieved test accuracies in the low 70% range. Therfore, your goal should be to build a model that is **credible, well-justified, and well-evaluated**, rather than chasing perfect scores.


![Samples from the FER2013 dataset](Samples-from-the-FER2013-dataset.png)


# Possible investigations

<!-- #region -->
 Below is an overview of the tasks that need to be undertaken:
### Tasks Overview

1. **Develop a Baseline Model**
    * Build a sensible baseline deep learning model for the dataset to establish an initial benchmark for performance.
2. **Enhance Performance** 
   Explore and compare three approaches to enhance the model's performance. These could include:
    * Implementing more complex or intricate models.
    * Applying data augmentation techniques.
    * Integrating residual links or other advanced architectures.
    * Tuning hyperparameters for optimization.
3. **Develop a Transfer Learning Pipeline**
    * Design a robust transfer learning-based pipeline for the dataset.
    * Investigate and compare the performance of transfer learning using the three pretrained models:
            - **VGG16**
            - **ResNet50**
            - **InceptionV3**

### Transfer Learning Investigation
Comprehensively explore and document the following aspects for each of the  three pretrained models:

* **Connected Layers:**
    - Justify the choices made regarding the size and structure of the connected (fully connected or dense) layers.
* **Fine-Tuning Approaches:**
    - Compare different fine-tuning strategies (e.g., single-stage vs. two-stage fine-tuning).
* **Computational Efficiency:**
    - Evaluate the computational time required for fine-tuning each pretrained model (VGG16, ResNet50, and InceptionV3).
* **Performance Differences:**
    - Analyse and compare the classification accuracy and overall performance of the three pretrained models (VGG16, ResNet50, and InceptionV3).
* **Other Significant Observations:**
    - Include any additional findings that highlight the strengths, limitations, or unique behaviours of each model.
 
### Interpreting Results
* **Outcome Analysis:**
    - Interpret the results of the investigations in relation to the dataset’s objectives and the models developed.
* **Pipeline Choices and Parameter Impact:**
    - Demonstrate the choices made regarding the pipeline, model architectures, and hyperparameters that influenced classification accuracy and model performance.
* **Practical Relevance:**
    - Discuss how these models could be applied in real-world scenarios to enable automated and objective analysis of the data.
 

### Ethical and Societal Considerations

Reflect on the implications of deploying such systems interms of using (Mattioli and Cabitza, 2024) :
	- Bias and fairness concerns
	- Misinterpretation of emotional states
	- Risks of use in high-stakes contexts (e.g. surveillance, hiring)


By following these tasks, you will effectively demonstrate the impact of transfer learning and highlight how model choices and parameter optimization can improve classification performance. show good awareness of the ethical considerations of ML apllication in area. 
<!-- #endregion -->

# Your report


You are required to write a concise report detailing your investigations. The report should briefly outline the aims and objectives of your machine learning model and relate them to its broader context.

### Report Content
Your report should include the following:

1. **Headline Results:**
    * Summarize the key results of your models, highlighting their overall performance and accuracy.
2. **Techniques Used:**
    * Discuss the techniques you applied, the reasons for using them, and their effectiveness in improving model accuracy.
3. **Evaluation of Objectives:**
    * Analyse how well the developed models meet the overall aims and objectives of your project.

### Specific Aspects to Consider

1. **Potential Applications:**
    *Discuss possible real-world applications of your developed models.
2. **Comparison of Approaches:**
    * Identify and justify the most effective approach for classifying the data, explaining why it performed best.
3. **Wider Implications and Ethical Issues:**
    * If high accuracy is achieved, what could be the wider implications of deploying the model?
    * Highlight any ethical considerations, such as data privacy, fairness, and potential consequences of automated EFR, use artile (Mattioli, and Cabitza, 2024) to help you discuss that.
4. **Bias in the Data:**
    * Reflect on whether there are inherent biases within the data that might make it an unreliable foundation for classification.

### Additional Notes

* As with previous TMAs in this module, you will not be assessed on the performance level your models achieve.
* Refer to the module VLE site for details regarding:
    - Report formatting guidelines.
    - Suggested section divisions.
    - Submission requirements.
    - Marking criteria.
This report is an opportunity to demonstrate your understanding of the techniques used, your analytical reasoning, and the broader context of your machine learning models.


## References:


-	Ekman, P., 1992. An argument for basic emotions. Cognition & emotion, 6(3-4), pp.169-200.
-	Pantic, M. and Rothkrantz, L.J.M., 2002. Automatic analysis of facial expressions: The state of the art. IEEE Transactions on pattern analysis and machine intelligence, 22(12), pp.1424-1445.
-	Mattioli, M. and Cabitza, F., 2024. Not in my face: Challenges and ethical considerations in automatic face emotion recognition technology. Machine Learning and Knowledge Extraction, 6(4), pp.2201-2231.
-	Li, S. and Deng, W., 2020. Deep facial expression recognition: A survey. IEEE transactions on affective computing, 13(3), pp.1195-1215.
-	Martinez, B., Valstar, M.F., Jiang, B. and Pantic, M., 2017. Automatic analysis of facial actions: A survey. IEEE transactions on affective computing, 10(3), pp.325-347.
-  Barrett, L.F., Mesquita, B. and Gendron, M., 2011. Context in emotion perception. Current directions in psychological science, 20(5), pp.286-290.


```python

```
