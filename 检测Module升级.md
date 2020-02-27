* 将PaddleDetection中的Faster-RCNN系列、YoloV3系列、SSD系列、RetinaNet系列升级至ModuleV2
* 将上述检测模型中涉及到的Backbone网络升级至ModuleV2，并且在检测网络中依赖于该Module进行组网
* 检测Module期望的功能：
  提供`object_detection`接口用于做预测，`context`接口用于获取计算图和输入输出，其中：
  ### FasterRCNN
  #### 需求
  * 获取训练program时，inputs需要image、im_shape、im_info、gt_label、gt_box、is_crowd
outputs除rcnn_head_feature_maps（BBoxHead._get_output() 中的 head_feat）之外还需要 rpn_cls_loss、rpn_reg_loss、outs
  * 获取预测、评估program时，inputs需要 image、im_info、im_shape，outputs除rcnn_head_feature_maps之外还需要rois
  #### 调用示例
  ```python
  import paddlehub as hub

  module = hub.Module(name="faster_rcnn_coco2017")
  inputs, outputs, program = module.context(trainable=True, phase="train")
  image = inputs["image"]
  image_shape = inputs["image_shape"]
  # rcnn_head_feature_maps: list of Variable
  rcnn_head_feature_maps = outputs["rcnn_head_feature_maps"]
    
  module = hub.Module(name="faster_rcnn_coco2017")
  inputs, outputs, program = module.context(phase="predict")
  image = inputs["image"]
  image_shape = inputs["image_shape"]
  # rcnn_head_feature_maps: list of Variable
  rcnn_head_feature_maps = outputs["rcnn_head_feature_maps"]
  ```

  ### YoloV3
  #### 需求
  * inputs需要image、im_shape
  * outputs需要YOLOv3Head._get_outputs() 中的各个block对应的tip
  #### 调用示例
  ```python
  yolov3 = hub.Module(name="yolov3_darknet53_coco2017")
  inputs, outputs, program = yolov3.context(trainable=True)
  image = inputs["image"]
  image_shape = inputs["image_shape"]
  # head_features: list of Variable
  head_features = outputs["head_features"]
  ```
  ### SSD
  #### 需求
  * inputs需要image、im_shape
  * outputs需要SSD.__init__()中的body_feats
  #### 调用示例
  ```python
  ssd = hub.Module(name="ssd_mobilenet_v1_pascal")
  inputs, outputs, program = ssd.context(trainable=True)
  image = inputs["image"]
  image_shape = inputs["image_shape"]
  # body_features: list of Variable
  body_features = outputs["body_features"]
  ```
  ### RetinaNet
  #### 需求
  * inputs需要image、im_shape
  * outputs需要fpn层输出
  #### 调用示例
  ```python
  module = hub.Module(name="retinanet_resnet50_coco2017")
  inputs, outputs, program = module.context(trainable=True)
  image = inputs["image"]
  image_shape = inputs["image_shape"]
  # body_features: list of Variable
  body_features = outputs["body_features"]
  ```
* 分类Module期望的功能：
  * 提供`classification`接口用于做预测，`context`接口用于获取计算图和输入输出
  * context返回的output里面，包含了所有关键的conv和池化层的输出结果（所谓的关键，指的是该层可能被用于作为后续其他网络的输入）

[ModuleV2编写教程](https://github.com/nepeplwu/HubModule/wiki/ModuleV2%E5%88%9B%E5%BB%BA%E6%B5%81%E7%A8%8B)