# YOLO Dataset Meta Files Report

## 1. Introduction
YOLO models require dataset configuration files.

## 2. YAML File
train: ./images/train
val: ./images/val

nc: 1
names: ['person']

## 3. Structure
images/train
images/val
labels/train
labels/val

## 4. Label Format
<class_id> <x_center> <y_center> <width> <height>

Example:
0 0.5 0.5 0.3 0.4

## 5. Conclusion
These files help YOLO understand data.
