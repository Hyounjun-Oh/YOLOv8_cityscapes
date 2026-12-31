# YOLOv8_cityscapes
 
This repository provides guidelines on how to apply the Cityscapes[1] dataset to YOLOv8[2] semantic segmentation.
 
## Features 
Due to the incompatibility between the datasets, a conversion process is necessary. The Cityscapes dataset is primarily annotated with polygons in image coordinates for semantic segmentation. However, YOLOv8 requires a different format where objects are segmented with polygons in normalized coordinates. Therefore, the JSON files from the Cityscapes dataset need to be converted to .txt format, removing entries with a label value of 255. After this, the names of the images and the converted .txt annotation files should be made identical. Finally, a data.yaml file should be created at the root of the dataset directory, specifying the train, valid, and test folders containing the data, and entering the label values.

## CLI command

```python
python convert.py <annotation_folder_path>
``` 
## Demo
Inside the result_example folder, you will find model files trained with a small subset of the Cityscapes dataset. This repository includes a few images as examples to show how to input data into the YOLOv8 model. For actual training, please use more data.

The model trained with this data has been applied to the Cityscapes video.
Below is the GIF.
![alt text](https://github.com/Hyounjun-Oh/YOLOv8_cityscapes/blob/main/yolov8_cityscapes_.gif?raw=true 'YOLOv8 Cityscapes semantic segmentation')

## License

Different parts of this repository are under different terms - see [LICENSE.txt](LICENSE.txt) for details.

- **Code and documentation** (`convert.py`, this README): MIT License.
- **Cityscapes-derived files** (`cityscapes_yolo/`, the `train_batch*` / `val_batch*` images in `result_example/`, and the GIF): not covered by the MIT License. They are subject to the [Cityscapes Terms of Use and License Agreement](https://www.cityscapes-dataset.com/license/).
- **Model files** (`result_example/weights/`): trained with [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics), which is licensed under AGPL-3.0. According to [Ultralytics](https://www.ultralytics.com/license), models trained with it are covered by AGPL-3.0 as well, so these files are not covered by the MIT License. The Cityscapes restriction to non-commercial use applies to them in addition.

## Attribution and Usage

This project uses data from the [Cityscapes Dataset](https://www.cityscapes-dataset.com/) [1]. Its use is governed by the [Cityscapes Terms of Use and License Agreement](https://www.cityscapes-dataset.com/license/), which is the authoritative text. Among other things:

- The dataset may be used for non-commercial purposes only. Neither the dataset nor any derivative work may be used for commercial purposes.
- A reference to the Cityscapes Dataset must be included in any work that makes use of it.
- The dataset and modified versions of it must not be distributed. Models trained on it may be distributed as abstract representations of the dataset, as long as they do not allow the dataset to be recovered.

To work with Cityscapes, register at the official website and download the dataset there. Do not copy or redistribute the Cityscapes-derived files of this repository.


##  Cites
[1] M. Cordts, M. Omran, S. Ramos, T. Rehfeld, M. Enzweiler, R. Benenson, U. Franke, S. Roth, and B. Schiele, “The Cityscapes Dataset for Semantic Urban Scene Understanding,” in Proc. of the IEEE Conference on Computer Vision and Pattern Recognition (CVPR), 2016.

[2] YOLOv8 : https://github.com/ultralytics/ultralytics





