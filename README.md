# Microplastic Segmentation

Detecting microplastics in wastewater images with segmentation techniques. This is the code of my Bachelor's thesis in Computer Engineering at the University of Naples Federico II (2024, supervisor: Prof. Luisa Verdoliva).

## Approach

The notebooks compare two families of models on the same binary task (microplastic vs background), at 256×256 pixels.

| Notebook | Model | Training |
|---|---|---|
| `18Unet_microplastics.ipynb` | U-Net with ResNet-18 encoder | ImageNet weights, frozen encoder |
| `50Unet_microplastics.ipynb` | U-Net with ResNet-50 encoder | From scratch |
| `SAM2.1-tiny_microplastics.ipynb` | Segment Anything 2 (tiny) | Pretrained, automatic masks, no fine-tuning |
| `SAM2.1-base_microplastics.ipynb` | Segment Anything 2 (the saved version loads the tiny checkpoint) | Pretrained, automatic masks, no fine-tuning |

The U-Nets are trained on 1,531 images and checked on 202, with binary cross-entropy loss and SGD.

## Results

Models are evaluated with precision, recall, F1-score and IoU. The full numbers and plots are in the notebooks.

Among the U-Nets, the pretrained ResNet-18 did better than the ResNet-50 trained from scratch (mean IoU 0.10 vs 0.03 in the saved runs). Absolute values are low: the particles are small and hard to tell from the background, which makes this a difficult task.

## What I would improve

| Idea | Why |
|---|---|
| Dice or Focal loss | Better suited to rare, small objects |
| Higher resolution or image tiles | Resizing to 256×256 loses the smallest particles |
| Fine-tuning SAM 2 on this dataset | It is currently used as is |

## How to run

The notebooks were written for Google Colab and read images and weights from Google Drive. The dataset is not included: to run them, change the paths and use these folders.

| Folder | Content |
|---|---|
| `dataset/0_train/` | Training images |
| `dataset/0_train_bi/` | Training binary masks |
| `dataset/2_test/` | Test images |
| `dataset/2_test_bi/` | Test binary masks |

Main libraries: PyTorch, segmentation-models-pytorch, SAM 2, OpenCV, scikit-learn, Matplotlib.

## Related work

I also co-authored [Garbage Control Project](https://github.com/Leonard2310/Garbage_Control_Project), which segments litter in natural and urban scenes.
