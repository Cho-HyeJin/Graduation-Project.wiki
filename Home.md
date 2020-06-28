Welcome to the Graduation-Project wiki!

# [ PowL ]
# (Pet’s own bowL)

***


## INDEX
### 1. Introduction
### 2. Whole system
### 3. Technology
### 4. Implementation
### 5. Modeling & Architecture
### 6. Market Analysis & Marketing
### 7. Reference

***


## 1. Introduction
 ### - Motivation
Currently, many households live with their pets. When you raise multiple pets, you should feed them the right feed. For example, obese dogs should take measures such as feed for divers and feeding puppies with nutritious food.
However, the project 'PowL' was planned to prevent the owner from eating feed that was not suitable for him when he or she is not watching.
 ### - Similar products
I will introduce two similar products that are already released.
First of all, the product called 'Pet Station' has motion detection function, automatic feeding function, and app linkage function.
The second product is called 'iCook', which has timer function and cover function. However, in the case of a cover, it must be manually closed.
 ### - Difference
Differentiate 'PowL' from existing products as follows. Based on the analysis of images, the variety classification is carried out, and if it is not a designated pet, the food is prevented from being eaten.


***

## 2. Whole system
 First, the app or the camera of the catering machine will designate a pet to be the owner of the bowl. When it's time to eat and the picture of the pet is taken in front of the feeding machine, the image is delivered to the algorithm (or server). According to the analysis, if the pet is the designated owner, the feed can be eaten, and the blockboard will be closed to prevent the pet from being eaten unless it is the designated owner.


***

## 3. Technology
- Tools required are as follows. There are raspberry pie, Python, and OpenCiv needed for deep learning. It also needs an Android studio to be used for app expansion later.
- The hardware part requires a camera to capture images and a servomotor to assist with the movement of the blockboard, and finally, the functions of the existing arrangement were integrated or modified.

***

## 4. Implementation
 ### - First is the variety part. It used a Stanford dog dataset, with 150 species and about 20,000 data. The labelled like the file name of the marked part. The tensorflow version is set at 1.13.1, the width at 4000 and the running rate at 0.01 .
 The model used 'Inception v3 with Imagenet', and Inception v3 combines CNN and Softmax.
 When put Yorkshire terrier as a test, the accuracy was not high. The reason is that 'Australian Terrier', 'Silky Terrier' and 'Yorkshire Terrier' look alike. So, in this case, we will combine them into higher breeds and solve them by attaching new labels.


 ### - Second is the Embedded software and hardware parts. The model is 'Raspberry Pi 3 B+', and the three unit codes are largely implemented: <Making block board>, <Taking video>, and <Extracting frames from video>.
 <Making block board> is implemented by connecting the blockboard and servo motor, and the main pins used in raspberry pie are 2, 4, 6, 8, 10, and 12.
  As a test, I tried three times under the assumption that 0 is false and 1 is true. The first attempt and the second attempt operated the blockboard with a "false," and the third attempt meant that the pet designated as "true" was right, so the blockboard did not work and maintained its position.
 <Taking video> section is a code for filming videos with camera modules. You can set the quality of the camera, the name of the video, and the time of filming. (The library used here is intended to be described at once behind the scenes.)
 <Extracting frames from video> is a code that takes the saved video from here and separates it into frames. You can set the time interval.
  * In the last semester, the three unit codes were upgraded by improving the readability of each code. We also worked on integrating these three unit codes into one. Finally, a complete overview was taken to facilitate the insertion and integration of other parts.
 
 (1). Used Library
   - [picamera](https://webnautes.tistory.com/929)
   - [RPi.GPIO as GPIO](https://m.blog.naver.com/audiendo/220771658560)
   - [cv2](https://blog.xcoda.net/97)
   - time
   - datetime

 (2). To use hardware, the <Picamera> library and <RPi.GPIO as GPIO Library> is required. These two should be installed in the Raspberry Pi terminal and updated the Raspberry Pi model's software. The commands are 'opt-get update' and 'opt-get upgrade'.
 
 (3). <cv2> library was later required for image analysis to distinguish varieties, so the library was installed in advance. Likewise, after installation, we updated and upgraded the software of the Raspberry Pi model.
 
 (4). <time> and <datetime> library are used in the unit code <Taking video> mentioned earlier. When filming and saving the video, the video name was set to the date and time of that time.
 
 ### - The application was planned for remote operation with Raspberry Pie. The initial starting screen, home screen, and home screen are composed of UI with multiple menus.
  There is a filming function and a database of SQLite. Photos will be saved and Raspberry pie information will be saved.
It is planning to implement functions of 'home screen, photo, real-time check, remote control, and progress' on its menu.

***

## 5. Modeling & Architecture
### - Component Diagram: 
Initially it was composed with three components: feeder, server and application, but with the use of new embedded technology in mind. As a result, the server and feeder were combined into one element, and the application was added and the direction of proceeding to two elements was decided.
### - Layered pattern: 
At the top layer are app-based user interfaces, pet apps, etc. Second, there are app management, video storage management, ID management, etc. The third application service layer includes push message notification, video playback, easy-to-see UI, video record repository, and interworking with the food processor. Common service layers include login, video storage and monitoring, video processing, application storage, and video download.

***

## 6. Market Analysis & Marketing
### - Expected proper price
 The most famous and well-finished similar product on the market is 'Petstation.' The lowest price for the pet station is about 190,000 won. Although 'PowL' is not complete, if the product is assumed to be finished, it will cost as much as the deep learning function and block function. In addition, additional costs can be incurred depending on whether or not the server is built.
### - Marketing
 Similarly, if 'PowL' is a finished product and marketing is done, 'Viral marketing' will be appropriate. Because of COVID-19, YouTube or various video media are popular these days, I think it would be good for people who raise pets to create content and conduct marketing.

***

## 7. Reference
- https://blog.naver.com/ssilverr/221039899563
- https://darkpgmr.tistory.com/153
- https://azure.microsoft.com/ko-kr/services/cognitive-services/face/#demo
- https://blog.naver.com/PostView.nhn?blogId=chandong83&logNo=220932327702&categoryNo=29&parentCategoryNo=0&viewDate=&currentPage=1&postListTopCurrentPage=1&from=postView
- https://steemit.com/kr/@codingart/6-8-opencv-catface
- https://m.blog.naver.com/PostView.nhn?blogId=einsbon&logNo=221215848541&proxyReferer=https:%2F%2Fwww.google.co.kr%2F
- https://findnew.tistory.com/8

***
Presentation link
-> https://youtu.be/b-Fk8uvfgO0
