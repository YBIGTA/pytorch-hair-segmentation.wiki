[Paper Link](http://www.eecs.qmul.ac.uk/~urm30/Doc/Publication/2018/IVC2018.pdf)

## ABSTRACT
- In this paper, the author build __a hair probability map__ by classifying overlapping patches describe by features extracted from a CNN. Then, they segment at pixel level uncertain areas by using LTP(Linear Ternary Pattern) features and SVM.
- Another contribution is __presenting and sharing _Figaro1k___, a database for hair detection containing 1050 unconstrained view images and subdivided into seven different hairstyle classes.

<br>
<br>
## 1. Introduction
- Problems of hair segmentation
<br> \- 1) __Wide number of variation__ in hairstyle, color and dye.
<br> \- 2) __The scarcity of shared databases__ annotated for hair detection from unconstrained views.

- Paper aims
<br> \- Performing a complete hair analysis (detection, segmentation, and hairstyle classification) form unconstrained view without a prior knowledge on body parts.

<br>
<br>
## 2. Proposed method
![image](https://preview.ibb.co/k0PqDV/figure.png)
### I. Hair segmentation at pixel level
\- a) feature extraction from high-probability-hair (in red) vs. non-hair regions (in grey)
<br> \- b) representation of hair vs. non-hair models of the specific image
<br> \- c) segmentation is performed as a patch classification step (central pixel classification) only on the uncertain region (in blue)

![image](https://image.ibb.co/hjZt0A/fig2.png)
### II. Hair Style Classification
\- Classification is performed on __a square moving window__ which extracts __non-overlapping square patches__ of size 35 × 35 from the segmented hair region and __classify them into one hairstyle class__. The overall hairstyle class is eventually obtained by employing __a majority voting scheme on patch classification results__.

<br>
<br>
## 3. Experimental results
![image](https://image.ibb.co/kL1Fxq/performance.png)
<br>
![image](https://preview.ibb.co/ixuFVA/result.png)
\- Fourteen examples (two per hairstyle class) of the proposed method are shown. Displayed outputs for each example: original image (RGB), ground truth (overlay in blue),
hair detection method (overlay in yellow), and final segmentation step (overlay in red).
