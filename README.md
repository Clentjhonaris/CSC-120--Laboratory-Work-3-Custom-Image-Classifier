# CSC-120--Laboratory-Work-3-Custom-Image-Classifier

# Custom-Image-Classifier

# DRIVE LINK
https://colab.research.google.com/drive/1gZwMEJZ__b5i07wnR-mqtKAqt3TGhcRx?usp=sharing

---

## 1. Dataset Preparation

**Q1: How did you organize your dataset in Google Drive?**  
The dataset was organized by creating a main folder called Image_Dataset, where each subfolder represents a distinct class or category containing images of the same object or tree. Using tf.keras.utils.image_dataset_from_directory(), TensorFlow loaded a total of 5,580 images and automatically split them into an 80/20 ratio — 4,464 images for training and 1,116 images for validation.

**Q2: Why is folder structure important for TensorFlow image loading?**  
TensorFlow reads the folder names inside Image_Dataset as the class labels automatically. So if a folder is named "Rose", TensorFlow knows every image inside it belongs to the Rose class. This is how class_names gets populated — it directly comes from those subfolder names. If the folders are messy, mislabeled, or disorganized, class_names will be wrong, and the model will learn incorrect associations between images and labels, making the entire training process unreliable.

---

## 2. Model Training

**Q1: What is the role of convolutional layers in image classification?**  
Convolutional layers help the model find patterns in images, like edges, shapes, and textures. These patterns help the model recognize objects in the image.

**Q2: Why do we split data into training and validation sets?**
We split the data so we have a way to check if the model is actually learning or just memorizing. The training set (4,069 images) teaches the model and the validation set (1,017 images) tests it on images it has never seen before. Without the validation set we wouldn't know if the model works in real life or not.

---

## 3. Performance Analysis

**Q1: What accuracy did your model achieve?** 
The first basic model reached a validation accuracy of 74.53% after 10 epochs. After improving it with data augmentation and dropout, it reached a validation accuracy of 97.58% after 15 epochs with a training accuracy of 75.45%. The improved model is clearly better because the training and validation accuracy are very close to each other, which means it is not overfitting anymore.

**Q2: How did the number of images affect the model’s performance?**  
We had about 300 images per class on average which is just enough to train a decent model. The accuracy of around 97.58% makes sense for this dataset size. If we had more images per class, like 500 or more, the model would likely perform better because it would see more variety of each plant in different lighting, angles, and backgrounds.

---

## 4. Critical Thinking

**Q1: What challenges did you encounter while using your own dataset?**
While using my own dataset, I encountered challenges such as collecting enough images, dealing with low-quality images and watermarks, and having images that looked very similar between classes, which made training harder.

**Q2: How can data augmentation improve your model?**  
data augmentation was especially helpful because we only had around 300 images per class on average. With a limited dataset, the model is at risk of overfitting — meaning it performs well on training data but poorly on new images. By augmenting the data, the model becomes more exposed to different lighting conditions, angles, and backgrounds, which makes it more capable of correctly identifying ornamental plants in real-world scenarios. This is also reflected in the results, where the improved model with augmentation achieved a validation accuracy of 97.58% with training and validation accuracy staying very close to each other, indicating that overfitting was significantly reduced.


---

## 5. Application

**Q1: Suggest a real-world application for your trained model.**
The model can be used in **treea identification apps**, where a user takes a picture of a trees, and the system identifies the tree species.

**Q2: How can this system be integrated into a mobile or web application?**  
The trained model can be connected to a mobile or web app. Users upload an image, and the system sends it to the model. The model predicts and shows the result.

### Activity 3A: Improving and Evaluating a Custom Image Classifier

## 6. Visualization & Overfitting

**Q1: What signs indicated overfitting in your first model?**  
The biggest sign of overfitting was the huge gap between training and validation accuracy. By Epoch 5, the training accuracy was already at 99.31% but the validation accuracy was only 97.58% — a difference of about 2%. The training loss also kept dropping to very low values like 0.04 while the validation loss stayed high around 1.0.

*Q2: How did data augmentation affect validation accuracy?**  
Data augmentation had a significant positive effect on the validation accuracy of the model. Before applying data augmentation, the model was overfitting — the training accuracy reached 99.31% while the validation accuracy was only at 97.58%, showing that the model was too focused on memorizing the training images rather than learning the actual features of each ornamental plant.

---

## 7. Model Improvement

**Q1: What is the purpose of dropout layers?**  
Dropout works by randomly turning off or ignoring a certain percentage of neurons in the layer during each training step. This forces the model to not rely too heavily on any single neuron or specific pattern, and instead learn more spread out and generalized features from the data.

**Q2: Why does data augmentation improve generalization?**  
Data augmentation improves generalization because it exposes the model to a wider variety of image conditions during training without needing to collect additional images. By applying random transformations such as flipping, rotating, zooming, and adjusting brightness to the existing ornamental plant images, the model learns to recognize each plant class under different angles, lighting conditions, and backgrounds. This makes the model more flexible and capable of correctly identifying plants in real-world scenarios where images will not always look the same as the training photos.

---

## 8. Performance Comparison

**Q1: Compare accuracy before and after improvements.**  
## Model Performance Comparison (LW3)
```
Metric                  Baseline Model      Improved Model
----------------------  ------------------  ------------------
Training Accuracy       96.17%               99.31%
Validation Accuracy     74.53%               97.58%
Training Loss          0.1491                0.0215
Validation Loss         1.1841               0.1252
Generalization Gap      ~21%                 ~ 1.5%
```
Even though the improved model has lower training accuracy, it's actually the better model because its training and validation results are almost the same which means it generalizes well to new images.

**Q2: Which technique contributed most to improvement?**
While both data augmentation and dropout regularization were applied together, data augmentation had the most direct impact because it addressed the root cause of the problem — the limited number of images per class in the Image_Dataset folder.

---

## 9. Deployment & Application

**Q1: Why is saving the model important?**  
Saving the model is important because it allows the trained ornamental plant classification model to be reused and deployed without having to go through the entire training process again from scratch. Training a deep learning model is time-consuming and computationally expensive, especially when working with a dataset of 5,580 images across multiple ornamental plant categories. By saving the model after training, all the learned weights, parameters, and configurations are preserved so they can be loaded and used at any time.

**Q2: How can this model be deployed in a real-world system?** 

The trained ornamental plant classification model can be deployed in a real-world system in several practical ways. Since the model has already been saved after achieving a training accuracy of 99.31% and a validation accuracy of 97.58%, it is ready to be integrated into different platforms and applications that can make plant identification accessible to everyday users.Mobile Application 



