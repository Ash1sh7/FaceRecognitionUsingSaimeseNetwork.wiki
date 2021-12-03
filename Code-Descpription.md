1) Collect images
Using simple_image_download Python library some celeb faces are collected (data-downloading.py).

(2) Extract faces
Faces were extracted using MTCNN (face-extraction.py).
(3) Select Faces
Some faces are missing or unwanted faces are found from the downloaded images via simple_image_download library.
The selection of the faces are done manually by checking the images one after another.
(4) Convert the extracted face images to grayscale
Selected images (faces) were converted to grayscale (convert-to-gray.py).
(5) Save the pairs dataset as numpy format
(face-data-preparation.py)
similar pairs and dissimilar pairs dataset are randomly chosen and saved as numpy data format.
(6) Train
(face-train.py)
Distance measure (Euclidian distance)
Loss(cost) function: Contrastive Loss
(7) Predict
(face-prediction.py)
Firstly, a reference(anchor) image is chosen and feed-forwarded through the trained Siamese network to get the embedding(feature) vector - featVec_1.
Next, an image per the category is chosen and feed-forwarded through the trained Siamese network to get the embedding(feature) vector - featVec_i, i = 1, ..., N where N is the number of categories.
Next, find i such that the distance of featVec_i from featVec_1 is minimum and then i is the category the reference(anchor) belongs to.
(8)App
(app.py)
Test in your web browser using the Flask app!
[https://github.com/Ash1sh7/FaceRecognitionUsingSaimeseNetwork/blob/main/IMAGE%2010.jpg](https://github.com/Ash1sh7/FaceRecognitionUsingSaimeseNetwork/blob/main/IMAGE%2010.jpg)
