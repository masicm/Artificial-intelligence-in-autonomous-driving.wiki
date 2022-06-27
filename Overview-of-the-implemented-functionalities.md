## Object detection

We used a trained [YOLOv5 neural network](https://github.com/ultralytics/yolov5?fbclid=IwAR0cAWP8gWdvjQoiMXA0zbn-w3jfynUmn2UBRM86waXxCvi9sncrTI9lTHE) for real time object detection in our Carla simulations. 
YOLOv5 detection was working more than satisfactory for us, recognizing objects even from far away with quite reliable certainty. The only problem was with the real time detection, working really slow and slowing down our simulation stream too much. That prevented us from continuing with use of the network recognition system for implementing ACC. Instead, we installed obstacle detector sensor on our main vehicle and took data from it.


## Traffic signs detection and recognition

For traffic signs real time detection, we used [YOLOv3 and YOLOv4](https://github.com/Alzaib/Traffic-Signs-Detection-Tensorflow-YOLOv3-YOLOv4?fbclid=IwAR24cSrCHDPCdtBPa3j7XS-2rbIVPbD5aIVqQIvQPRSOH7u1m-uq3jxxL18) pre-trained neural networks. Although the detection was slowing our simulation stream down noticeably, in the end we managed to achieve around 15 fps streaming quality, which was enough to demonstrate our implemented functionalities.

### Adjusting vehicle speed to detected speed limits

When our vehicle camera sensor displays traffic sign, we take information our YOLO network has provided for us (which sign has the neural network detected and recognized) and we adapt our vehicle's speed to the detected limit.


## Adaptive Cruise Control - like system for maintaining safe distance 
## Detecting vehicles in front of our car
### delovanje
## Adjusting vehicle speed to maintain safe distance
### delovanje