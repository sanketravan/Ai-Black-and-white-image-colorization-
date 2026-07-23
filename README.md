#  AI Black & White Image Colorization

An AI-powered image colorization application that automatically converts grayscale (black & white) images into realistic colored images using OpenCV and a pre-trained Deep Learning model based on the Caffe framework.

##  Overview

Old black-and-white photographs often lose their visual appeal due to the absence of color. This project leverages Deep Learning and Computer Vision techniques to restore these images by predicting natural colors for grayscale photographs.

The application uses a pre-trained colorization model to generate visually appealing and realistic colorized outputs while preserving image details.

##  Features

-  Automatic black & white image colorization
-  AI-powered Deep Learning model
-  Fast image processing using OpenCV
-  Produces realistic colorized images
-  Supports JPG, JPEG and PNG images
-  Simple and user-friendly interface
-  High-quality output generation


##  Tech Stack

- Python
- OpenCV
- NumPy
- Deep Learning (Caffe Model)
- Computer Vision


##  Project Structure

AI-Black-and-White-Image-Colorization/
│
├── images/                 # Input images
├── output/                 # Colorized output images
├── models/
│   ├── colorization_deploy_v2.prototxt
│   ├── colorization_release_v2.caffemodel
│   └── pts_in_hull.npy
├── app.py
├── requirements.txt
├── README.md
└── LICENSE

## 🧠 How It Works

1. Load the grayscale image.
2. Convert the image into the LAB color space.
3. Extract the L (Lightness) channel.
4. Feed the image into the pre-trained Deep Learning model.
5. Predict the A and B color channels.
6. Merge the predicted channels with the original L channel.
7. Convert the LAB image back to RGB.
8. Save the final colorized image.


## 📈 Applications

- Photo restoration
- Historical image enhancement
- Digital archiving
- Museum image restoration
- Image editing
- Photography enhancement

---

## 🔮 Future Enhancements

- Real-time image colorization
- Video colorization
- Web application deployment
- Batch image processing
- Multiple AI model support
- Drag-and-drop interface
- Cloud deployment
  

