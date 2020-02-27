假设准备创建的模型信息为：
```yaml
name: yolov3
version: 1.0.0
type: cv/object_detection
author: paddle
author_email: paddlepaddle@baidu.com
summary: for test
```
创建步骤如下：
1. 创建一个名字叫做yolov3的目录
2. 在目录中创建一个module.py文件
3. module.py中应该包含一个继承了hub.Module的类（类名可以随意起，但是建议和模型名称一致），用moduleinfo填写模型信息
```python
import paddlehub as hub
from paddlehub.module.module import moduleinfo
@moduleinfo(
    name="yolov3",
    version="1.0.0",
    type="cv/object_detection",
    summary="for test",
    author="paddle",
    author_email="paddlepaddle@baidu.com"
)
class YoloV3(hub.Module):
    ...
```
4. 上述YoloV3类，如果准备做一些初始化操作，需要继承_initialize方法（默认的__init__另有他用，不可继承）
5. 如果在该目录下存在其他工具类需要引用，例如processor.py，则引用的方法应该为
```python
# 避免与其他Module出现同名模块
import yolov3.processor
```
6. Module中自带有directory属性，该属性指向了Module实际所在路径，当需要加载参数时，可以通过该路径找到实际的参数所在路径
7. 当完成代码编写后，假设代码所在路径为"/home/xxxx/yolov3"，则测试加载该Module的方法为
```python
import paddlehub as hub
yolov3 = hub.Module(directory="/home/xxxx/yolov3")
```