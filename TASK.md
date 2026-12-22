# Detect and classify a measurement window

Train a YOLO detector for the measurement window on a photographed test kit, then train a YOLO classifier on the cropped window. Serve the two models behind one HTTP endpoint. The response is the classification result only. The cropped window from the detector is saved to disk.

## The window

The window is the clear rectangular slot on the cassette where the test result is visible. It is the transparent opening over the strip, not the plastic body, the sample well, the QR code, or the printed labels beside the slot. Draw the detection box tightly around that clear slot.

## Dataset

You will receive kit photos. Label every training and validation image for detection yourself. Use one class, `window`.

The photos also belong to one of three classes: `valid`, `invalid`, or `empty`. Use those labels for classification after the window has been cropped. Do not add classes.

## Steps

### 1. Label the images

Use [Make Sense](https://www.makesense.ai/) and export YOLO text labels. One `.txt` file per image, with the same file stem. Each line is `class x_center y_center width height`, with values normalized between 0 and 1.

### 2. Augment the training set

Use Albumentations. Apply augmentation only to the training images, and update each window box with the image. Split into training and validation before augmenting. Do not augment the validation images. Keep at least one image of each classification class in the validation set.

### 3. Train the detector

Use Ultralytics YOLO. Train a detection model for the `window` class. Report precision, recall, and mAP on the validation images.

### 4. Train the classifier

Use the trained detector to crop the window from each labeled photo. Use Ultralytics YOLO classification on those crops for `valid`, `invalid`, and `empty`.

Save the best detector weights and the best classifier weights. The API loads those files. It does not train on a request.

### 5. Build the endpoint

Use FastAPI.

`POST /api/kit/classify/`

The request is multipart form data with one image file.

Run the detector, crop the window, and save that crop as an image file. Run the classifier on the same crop. The response body is only the classification result:

```json
{"result": "valid"}

## Final Deliverables
- The final application code with setup instructions.
- The training scripts.
