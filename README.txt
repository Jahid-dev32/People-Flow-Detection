
# People Flow Detection using Object Tracking & Heatmap

## 1. Project Description

This project detects and tracks people in a video.
It counts people entering and exiting a defined area
using two horizontal lines.

It also generates a movement heatmap.

## 2. Detection Method

YOLOv8 Nano is used for person detection.

Only the person class (Class ID 0) is detected.

## 3. Object Tracking

ByteTrack is used to track people across video frames.

Each person receives a unique tracking ID.

## 4. Line Coordinates

Upper Line (IN): Y = 186

Lower Line (OUT): Y = 779

## 5. IN Counting Logic

When a person's center moves downward and crosses
the upper line, the person is counted as IN.

## 6. OUT Counting Logic

When a person's center moves upward and crosses
the lower line, the person is counted as OUT.

Each tracking ID is counted only once per direction.

## 7. Heatmap Generation

The center points of detected people are collected
throughout the video.

Gaussian Blur and OpenCV COLORMAP_JET are used
to generate the movement heatmap.

## 8. Final Results

Total IN: 13

Total OUT: 8

## 9. Technologies Used

- Python
- Google Colab
- YOLOv8
- ByteTrack
- OpenCV
- NumPy
- Matplotlib

## 10. Output Files

- output_video.mp4
- final_heatmap.jpg
- heatmap_overlay.jpg


## Project Output Video

Click below to watch the final output video.

[Watch People Flow Detection Video](https://drive.google.com/file/d/16K2UvjoldBmqLphBob8Y9XejsNQdw-fr/view?usp=sharing)
