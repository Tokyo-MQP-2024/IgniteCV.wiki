# Purpose

The purpose of this function is to determine the pixel length and width of an objects detected in an image. 

# Usage

## 1. Select Image

An image must be selected before applying any transformations. Click the `Select Image` button to choose an image from the filesystem.

## 2. Threshold Type

Select from a variety of thresholding methods to isolate objects from the background for better detection.

The program uses [cv::threshold](https://docs.opencv.org/3.4/d7/d1b/group__imgproc__misc.html#gae8a4a146d1ca78c626a53577199e9c57).
The parameter *maxval* is set to 255, and *thresh* is determined by the UI slider


For more information, view the [OpenCV threshold tutorial](https://docs.opencv.org/3.4/db/d8e/tutorial_threshold.html)

## 3. Region of Interest

Note: If checkbox is checked, the prompt will show up after clicking "Run"

Abbreviated as ROI in the program, this allows the user to select a region of interest with the cursor. After selecting, press SPACE or ENTER to confirm. 
CANCELLING WILL CRASH THE PROGRAM - FIX COMING SOON

If "Manual Mode" is selected, the user can manually fill in the values. Using ROI without manual mode will automatically populate the fields, allowing consistent region selection across different images.
