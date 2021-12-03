## 1. Download the code from GitHub Repository.



![](https://github.com/Ash1sh7/FaceRecognitionUsingSaimeseNetwork/blob/main/wiki_images/2021-12-03.png)



## 2. Then delete the simple_images folder(when you run __data-downloading.py__ it creates a simple_images Folder with celebrity images). Then delete the images present in dataset\faces and dataset\gray_faces(which gets created when you run __face-extraction.py__ and __convert-to-gray.py__) and the files in dataset\numpy(Creates when you run __data-preparation.py__).


## 3. Steps to Run the code:

  ## > data-downloading.py  (Creates a folder simple_images with celebrities)


![](https://github.com/Ash1sh7/FaceRecognitionUsingSaimeseNetwork/blob/main/wiki_images/2021-12-02%20(23).png)


![](https://github.com/Ash1sh7/FaceRecognitionUsingSaimeseNetwork/blob/main/wiki_images/2021-12-02%20(23).png)


![](https://github.com/Ash1sh7/FaceRecognitionUsingSaimeseNetwork/blob/main/wiki_images/2021-12-02%20(25).png)



 ##  > face-extraction.py   (Creates extracted face images in dataset\faces)



![](https://github.com/Ash1sh7/FaceRecognitionUsingSaimeseNetwork/blob/main/wiki_images/2021-12-02%20(26).png)


![](https://github.com/Ash1sh7/FaceRecognitionUsingSaimeseNetwork/blob/main/wiki_images/2021-12-02%20(27).png)


![](https://github.com/Ash1sh7/FaceRecognitionUsingSaimeseNetwork/blob/main/wiki_images/2021-12-02%20(28).png)



##   > convert-to-gray.py   (Creates gray face images in dataset\gray_faces)


![](https://github.com/Ash1sh7/FaceRecognitionUsingSaimeseNetwork/blob/main/wiki_images/2021-12-02%20(29).png)


![](https://github.com/Ash1sh7/FaceRecognitionUsingSaimeseNetwork/blob/main/wiki_images/2021-12-02%20(30).png)


![](https://github.com/Ash1sh7/FaceRecognitionUsingSaimeseNetwork/blob/main/wiki_images/2021-12-02%20(31).png)


 ##  > face-data-preparation.py  (create x_file and y_file in dataset\numpy)(Siamese Network)


![](https://github.com/Ash1sh7/FaceRecognitionUsingSaimeseNetwork/blob/main/wiki_images/2021-12-02%20(21).png)


![](https://github.com/Ash1sh7/FaceRecognitionUsingSaimeseNetwork/blob/main/wiki_images/2021-12-02%20(22).png)


![](https://github.com/Ash1sh7/FaceRecognitionUsingSaimeseNetwork/blob/main/wiki_images/2021-12-02%20(32).png)



 ##  > run face-train.py  (Trains the model using Siamese Network)


![](https://github.com/Ash1sh7/FaceRecognitionUsingSaimeseNetwork/blob/main/wiki_images/WhatsApp%20Image%202021-12-02%20at%209.11.58%20PM%20(2).jpeg)


![](https://github.com/Ash1sh7/FaceRecognitionUsingSaimeseNetwork/blob/main/wiki_images/WhatsApp%20Image%202021-12-02%20at%209.11.58%20PM%20(3).jpeg)


![](https://github.com/Ash1sh7/FaceRecognitionUsingSaimeseNetwork/blob/main/wiki_images/WhatsApp%20Image%202021-12-02%20at%206.13.23%20PM.jpeg)


![](https://github.com/Ash1sh7/FaceRecognitionUsingSaimeseNetwork/blob/main/wiki_images/WhatsApp%20Image%202021-12-02%20at%206.13.22%20PM.jpeg)



##   >run face-prediction.py (Prediction is done with the help of Siamese Network)


![](https://github.com/Ash1sh7/FaceRecognitionUsingSaimeseNetwork/blob/main/wiki_images/WhatsApp%20Image%202021-12-02%20at%209.11.58%20PM%20(1).jpeg)


![](https://github.com/Ash1sh7/FaceRecognitionUsingSaimeseNetwork/blob/main/wiki_images/WhatsApp%20Image%202021-12-02%20at%209.11.58%20PM.jpeg)




##   >run app.py (Using Flask)



![](https://github.com/Ash1sh7/FaceRecognitionUsingSaimeseNetwork/blob/main/wiki_images/2021-12-02%20(7).png)



## copy the host link and paste it in the web.


![](https://github.com/Ash1sh7/FaceRecognitionUsingSaimeseNetwork/blob/main/wiki_images/2021-12-02%20(8).png)


![](https://github.com/Ash1sh7/FaceRecognitionUsingSaimeseNetwork/blob/main/wiki_images/2021-12-02%20(10).png)


![](https://github.com/Ash1sh7/FaceRecognitionUsingSaimeseNetwork/blob/main/wiki_images/2021-12-02%20(11).png)


![](https://github.com/Ash1sh7/FaceRecognitionUsingSaimeseNetwork/blob/main/wiki_images/2021-12-02%20(12).png)




