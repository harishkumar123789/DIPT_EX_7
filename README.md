# Ex.No: 7 - HOUGH TRANSFORM
### Developed By : HARISH KUMAR S
### Register Number : 212224230091

### Aim :
To implement the Hough Transform technique using Python and OpenCV to detect straight lines in an input image. The image is converted into grayscale, edges are detected using the Canny Edge Detector, and lines are identified using the Probabilistic Hough Transform.
### Apparatus Requirements : 
Hardware Requirements:
1. Computer or Laptop
2. Minimum 4 GB RAM
3. Webcam (not required for this experiment)
Software Requirements:
1. Python 3.x
2. Jupyter Notebook / Anaconda
3. OpenCV library (cv2)
4. NumPy library
5. Matplotlib library
### Procedure :
1. Import the required libraries such as OpenCV, NumPy, and Matplotlib.

2. Load the input image using the cv2.imread() function.

3. Convert the original image into a grayscale image using cv2.cvtColor().

4. Display both the original image and grayscale image using Matplotlib.

5. Apply the Canny Edge Detection technique using cv2.Canny() with threshold values of 50 and 150 to identify the edges in the image.

6. Display the detected edges.

7. Apply the Probabilistic Hough Transform using the cv2.HoughLinesP() function to detect straight lines.

8. Set the parameters such as:
- Resolution: 1
- Angular resolution: π/180
- Threshold: 100
- Minimum line length: 50
- Maximum line gap: 10
9. Extract the coordinates of the detected lines using a for loop.

10. Draw the detected lines on the original image using the cv2.line() function with green colour and thickness 2.

11. Finally, display the output image containing the detected straight lines.

### Program :

### Step 1 : Load the image using imread() from cv2 module and Convert the image to grayscale

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
image = cv2.imread('hari.jpeg')  # Replace 'image.jpg' with your image path
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert image to RGB for displaying
plt.title("Input Image")
plt.axis('on')
plt.imshow(gray_image, cmap='gray')
plt.title("Grayscale Image")
plt.axis('on')

```
### Step 2 : Using Canny operator from cv2, detect the edges of the image
```python
edges = cv2.Canny(gray_image, 50, 150)  # Canny edge detection with threshold values 50 and 150
# Canny Edge Detector output
plt.imshow(edges, cmap='gray')
plt.title("Canny Edge Detector")
plt.axis('on')
```
### Step 3 : Using the HoughLinesP(), detect line coordinates for every point in the image
```python
# The parameters of HoughLinesP are: image, resolution, threshold, minLineLength, maxLineGap
lines = cv2.HoughLinesP(edges, 1, np.pi / 180, 100, minLineLength=50, maxLineGap=10)
```
### Step 4 : Using a for loop, draw the lines on the original image using the detected coordinates
```python
if lines is not None:
    for line in lines:
        x1, y1, x2, y2 = line[0]  # Extract line coordinates
        cv2.line(image, (x1, y1), (x2, y2), (0, 255, 0), 2)

    print("Lines detected successfully!")

else:
    print("No lines detected in the image.")
# Display the result of Hough Transform (Image with lines)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Image with lines drawn
plt.title("Result of Hough Transform")
plt.axis('off')
```


### Output :
### Step 1 : Load the image using imread() from cv2 module and Convert the image to grayscale

<img width="299" height="393" alt="Screenshot 2026-11-17 224539" src="https://github.com/user-attachments/assets/618824b0-8763-4c5c-bd6c-f3d0a32fc63d" />

<img width="285" height="390" alt="Screenshot 2026-11-17 224600" src="https://github.com/user-attachments/assets/65a4ee5c-8058-41a6-900e-0ed3e94a5ec6" />


### Step 2 : Using Canny operator from cv2, detect the edges of the image

<img width="361" height="395" alt="Screenshot 2026-12-07 231105" src="https://github.com/user-attachments/assets/44315b94-05ac-45cc-8548-0dffcce3da42" />


### Step 4 : Using a for loop, draw the lines on the original image using the detected coordinates


<img width="305" height="392" alt="Screenshot 2026-12-07 231129" src="https://github.com/user-attachments/assets/f6b084e6-32a8-4c63-926f-00a2e5397912" />


### Result :
Thus, the Hough Transform technique was successfully implemented using Python and OpenCV. The straight lines in the input image were detected using the Canny Edge Detector and Probabilistic Hough Transform, and the detected lines were displayed on the original image.
