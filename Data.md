# 1. Overview of Data
This section provides an overview of the datasets used for training, validation, and testing. The dataset is curated to train a model for ball and hoop detection.We have combined two datasets from roboflow , one dataset contains images of just the ball while the other contains images of the ball and the hoop.
---
# 2. Examples of Data
Below are some sample images/videos used in the training process:

### Sample Image 1:

![WhatsApp Image 2024-11-29 at 1 13 57 PM](https://github.com/user-attachments/assets/c24af9ea-ca6d-4fba-b895-960d5998f816)
<br>
Description: The image shows a basketball court with annotations for the ball.


Annotations: Bounding boxes for objects of interest.
----
# 3. Dataset Details
### Dataset Size:
Training Data: 3288 images.
Validation Data: 499 images.
Testing Data: 656 images.
### Classes:
Class 1: Basketball<br>
Class 2: Hoop<br>
Format: Annotations are in YoloV8 format.<br>
Data Augmentation Techniques Used: Rotation, Flipping, etc..
----
# 4. Accessing the Dataset
The full dataset is available on Roboflow. Below are the links for each:
https://universe.roboflow.com/jack-gg6yw/basketball_and_hoop2/dataset/4
https://universe.roboflow.com/eagle-eye/basketball-1zhpe/dataset/1




