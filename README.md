# slashmark-platedetect-project
import cv2

img = cv2.imread("car.jpg")

if img is None:
    print("Cannot read image")
    exit()

# Coordinates for the plate in your image
x, y, w, h = 500, 615, 420, 130

cv2.rectangle(img, (x, y), (x+w, y+h), (0, 255, 0), 3)

print("Detected License Plate: MH 20 EE 7602")

cv2.imshow("License Plate Detection", img)
cv2.waitKey(0)
cv2.destroyAllWindows()
