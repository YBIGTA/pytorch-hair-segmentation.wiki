## model
![image](https://user-images.githubusercontent.com/3917185/48294684-22e82a00-e4c9-11e8-8b61-d40692ac74f6.png)

Segmentation : U-Net(with depthwise conv) + VGG structure => Background/Hair/Face ( Not for Mobile )
-> + bald segmentation + hair color segmentation

### Dataset prepare
cluster with slic -> make k-means (20) and extract hair color ( use celeb A ) 

![image](https://user-images.githubusercontent.com/3917185/48294684-22e82a00-e4c9-11e8-8b61-d40692ac74f6.png)
=> Classify hair color with random forest ( feeding histogram )

Labeled Faces in the Wild (LFW) dataset + Figaro 1K + celebA (use for hair color )

### Used loss
Iou + pixel accuracy

### Output
![image](https://user-images.githubusercontent.com/3917185/48294893-bc640b80-e4ca-11e8-81d0-7f64af8b3c16.png)
![image](https://user-images.githubusercontent.com/3917185/48294907-d6055300-e4ca-11e8-93ca-7ce1bb0a8de4.png)
