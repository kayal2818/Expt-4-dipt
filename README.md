# Expt-4-dipt
## Aim
To write a Python program using OpenCV to perform various geometric transformations on an image.

The program performs the following operations:

* Image Translation
* Image Scaling
* Image Shearing
* Image Reflection
* Image Rotation
* Image Cropping

## Software Used
* Anaconda – Python 3.7
* Jupyter Notebook / VS Code
* OpenCV (cv2)
* NumPy
* Matplotlib

## Algorithm
## Step 1:
Import the required libraries: OpenCV, NumPy, and Matplotlib.

## Step 2:
Read the input image in color mode.

## Step 3: Image Translation
Create a translation matrix to shift the image
Move the image 100 pixels to the right and 50 pixels down
Apply transformation using cv2.warpAffine()
Display original and translated images
## Step 4: Image Scaling
Resize the image using scaling factors:
5.0× in x direction
2.0× in y direction
Use cv2.resize()
Display original and scaled images
## Step 5: Image Shearing
Create shearing matrix
Apply shearing transformation using cv2.warpAffine()
Display original and sheared images
## Step 6: Image Reflection
Perform image reflection using cv2.flip()
Display reflected image
## Step 7: Image Rotation
Create rotation matrix for 45° rotation
Use cv2.getRotationMatrix2D() and cv2.warpAffine()
Display rotated image
## Step 8: Image Cropping
Define crop coordinates and dimensions
Extract selected image portion using array slicing
Display cropped image

## Program
## Developed By: KAYALVIZHI.V
## Register No: 212225040182
```
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Step 1: Load the image
image = cv2.imread('Qn4.jpg')

# Display original image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title("Original Image")
plt.axis('off')

# Step 2: Image Translation
tx, ty = 100, 50
M_translation = np.float32([[1, 0, tx], [0, 1, ty]])
translated_image = cv2.warpAffine(image, M_translation, (image.shape[1], image.shape[0]))

plt.imshow(cv2.cvtColor(translated_image, cv2.COLOR_BGR2RGB))
plt.title("Translated Image")
plt.axis('off')

# Step 3: Image Scaling
fx, fy = 5.0, 2.0
scaled_image = cv2.resize(image, None, fx=fx, fy=fy, interpolation=cv2.INTER_LINEAR)

plt.imshow(cv2.cvtColor(scaled_image, cv2.COLOR_BGR2RGB))
plt.title("Scaled Image")
plt.axis('off')

# Step 4: Image Shearing
shear_matrix = np.float32([[1, 0.5, 0], [0.5, 1, 0]])
sheared_image = cv2.warpAffine(image, shear_matrix, (image.shape[1], image.shape[0]))

plt.imshow(cv2.cvtColor(sheared_image, cv2.COLOR_BGR2RGB))
plt.title("Sheared Image")
plt.axis('off')

# Step 5: Image Reflection
reflected_image = cv2.flip(image, 2)

plt.imshow(cv2.cvtColor(reflected_image, cv2.COLOR_BGR2RGB))
plt.title("Reflected Image")
plt.axis('off')

# Step 6: Image Rotation
(height, width) = image.shape[:2]
angle = 45
center = (width // 2, height // 2)
M_rotation = cv2.getRotationMatrix2D(center, angle, 1)
rotated_image = cv2.warpAffine(image, M_rotation, (width, height))

plt.imshow(cv2.cvtColor(rotated_image, cv2.COLOR_BGR2RGB))
plt.title("Rotated Image")
plt.axis('off')

# Step 7: Image Cropping
x, y, w, h = 100, 100, 200, 150
cropped_image = image[y:y+h, x:x+w]

plt.imshow(cv2.cvtColor(cropped_image, cv2.COLOR_BGR2RGB))
plt.title("Cropped Image")
plt.axis('off')
```

## Output

## Output Image

<img width="334" height="510" alt="image" src="https://github.com/user-attachments/assets/e03e4a21-5986-4b05-add0-b0415255c14e" />

## Translated Image

<img width="363" height="519" alt="image" src="https://github.com/user-attachments/assets/9d3a2a89-39c0-4ef5-a247-ce812e45d781" />

## Scaled image

<img width="665" height="429" alt="image" src="https://github.com/user-attachments/assets/fa027371-6c33-45c8-8ce2-d3a4ade71ac4" />

## Sheared Image

<img width="356" height="510" alt="image" src="https://github.com/user-attachments/assets/620a7313-4a87-447c-84e9-c1d516d17643" />

## Reflected Image

<img width="336" height="516" alt="image" src="https://github.com/user-attachments/assets/d21d464e-0d9e-4d87-852b-862aca5430d7" />

## Image Rotation

<img width="364" height="508" alt="image" src="https://github.com/user-attachments/assets/b2e1bfc3-fcd0-4068-ab2f-78f01e205419" />

## Image Cropping

<img width="658" height="507" alt="image" src="https://github.com/user-attachments/assets/833f52dd-023e-4b2e-9fe1-86c762f74d94" />

## Result

Thus, various geometric transformations such as translation, scaling, shearing, reflection, rotation, and cropping are successfully performed using OpenCV.








