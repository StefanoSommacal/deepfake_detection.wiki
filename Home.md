# Deepfake Detection

## How does the app work?
1. one by one, extract all frames from the video
2. try to detect a face
3. if face is detected, predict using all three models
4. if prediction is done, draw bounding box with appropriate dimensions and colour on the frame
5. resize and save the frame on disk (less memory usage with resize)
6. create video with all extracted frames (same fps as original, of course)

## What is a model?

## How to read results
Every time a prediction is done, a float is returned. This number can go from 0 to 1. A return value of 0 means that the probability that the frame is manipulated is 0% according to the model that made the prediction. So, a value of 1 means 100% probability that the frame is fake for that particular model. 

Results are also recognizable by colour: 
- prediction >= 0.75 => red, high probability of manipulated frame
- 0.25 < prediction < 0.75 => orange, suspicious frame
- prediction <= 0.25 => green, low probability of manipulated frame

## Limitations
The main problem with this application is that the execution time is very long even with small videos.