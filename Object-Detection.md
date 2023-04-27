Object Detection Model

Business Context: Object detection models can be used in business contexts to detect computer hardware issues. This technology can help identify physical damage, missing components, signs of overheating, and outdated or incompatible hardware. By using object detection models, businesses can reduce downtime, improve productivity, and prevent hardware failures.

Objective: The objective of building a machine learning model for detecting computer hardware issues using object detection model to automate the process of identifying and diagnosing hardware problems. By developing an accurate and reliable model, businesses can reduce the need for manual inspections, which can be time-consuming and costly. 
As a demo step, build TFlite object detection model with 5 objects named Amber, Not_amber (Printer lights), USB port, LAN port & Power Supply. Later deploy this model in android device & integrate with Chabot. 

Data Preparation: Create folder for train & test data. Annotate images using LabelImg tool (tool link - https://github.com/heartexlabs/labelImg) & save annotated files in pascal VOC format. 

Model Building: Build tflite model with help TFlite_model_maker library (Document link - https://www.tensorflow.org/lite/models/modify/model_maker/object_detection ). 
1.	Upload annotated images & XML files to google drive
2.	Accordingly set working directory in google collab
3.	Install Tf_model_maker library & its dependency packages 
4.	Referred document has used annotated labels in csv format but architecture will accept pascal VOC format too (Link for YT video - https://www.youtube.com/watch?v=-ZyFYniGUsw )
5.	Choose an object detection model architecture between EfficientDet-lite0 to EfficientDet-lite4 based on accuracy & latency 
6.	Load image data using object_detector.DataLoader.from_pascal_voc function
7.	Run model with default parameters for 150 epochs (Epochs can be changed as per need)
8.	Test model on validation data with metrics like average precision & average recall
9.	Visualize model prediction on fresh images with help bounding boxes 
10.	Download model & send it to chatbot team for deployment & integration with GINA (Android device deployment link - https://developers.google.com/codelabs/tflite-object-detection-android#7 ) 






