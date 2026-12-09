# Experiment 9: Implementation of Erosion and Dilation

### Name: Parani Bala M
### Reg.no: 212224230192

## Aim
To implement erosion and dilation operations on an image using Python and OpenCV.

## Objectives
- To import OpenCV, NumPy, and Matplotlib libraries.
- To create a black image using NumPy.
- To insert text into the image using OpenCV.
- To display the input image.
- To perform erosion operation on the image.
- To perform dilation operation on the image.
- To display and observe the eroded and dilated images.

## Algorithm
1. Start the program.
2. Import OpenCV, NumPy, and Matplotlib libraries.
3. Create a black image of size 500 × 500 with three color channels.
4. Select the font using `cv2.FONT_HERSHEY_SIMPLEX`.
5. Insert the text "Hello World" into the image using `cv2.putText()`.
6. Display the input image with text using Matplotlib.
7. Create a 3 × 3 kernel using NumPy.
8. Apply erosion using `cv2.erode()` with one iteration.
9. Display the eroded image.
10. Apply dilation using `cv2.dilate()` with one iteration.
11. Display the dilated image.
12. Stop the program.

## Program

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

image = np.zeros((500, 500, 3), dtype=np.uint8)
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'Hello World', (100, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)

plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB for displaying
plt.title("Input Image with Text")
plt.axis('off')

kernel = np.ones((3, 3), np.uint8)
eroded_image = cv2.erode(image, kernel, iterations=1)

plt.imshow(cv2.cvtColor(eroded_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Eroded Image")
plt.axis('off')

dilated_image = cv2.dilate(image, kernel, iterations=1)

plt.imshow(cv2.cvtColor(dilated_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Dilated Image")
plt.axis('off')
```

## Output:
<img width="1288" height="890" alt="image" src="https://github.com/user-attachments/assets/beb74c58-2676-4281-9645-76279cd9b01a" />
<img width="1250" height="81" alt="image" src="https://github.com/user-attachments/assets/a64ed11c-cbdf-4e25-ac86-7724b511a7a2" />
<img width="1227" height="502" alt="image" src="https://github.com/user-attachments/assets/9e93c2cc-5a9f-4dc9-9c02-5de8c1ca384e" />
<img width="1228" height="503" alt="image" src="https://github.com/user-attachments/assets/ecb65137-d232-4c70-8b2f-ef63dcada3cb" />
<img width="1240" height="506" alt="image" src="https://github.com/user-attachments/assets/fb88fc0b-5d41-4de6-aeb8-e92c185ad301" />


## Result
Erosion and dilation operations were successfully implemented using OpenCV. A black image containing the text "Hello World" was created. The erosion operation reduced the thickness of the text, while the dilation operation increased the thickness of the text. The input, eroded, and dilated images were displayed using Matplotlib.
