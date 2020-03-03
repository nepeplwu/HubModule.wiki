# 如何编写一个PaddleHub Module

## 模型基本信息

我们准备编写一个用于做情感分析的PaddleHub Module，Module的基本信息如下：
```yaml
name: senta_test
version: 1.0.0
summary: This is a PaddleHub Module. Just for test.
author: anonymous
author_email: 
type: nlp/sentiment_analysis
```

Module存在一个接口sentiment_classify，用于接收传入文本，并给出文本的情感倾向（正面/负面），支持python接口调用和命令行调用。
```python
import paddlehub as hub

senta_test = hub.Module(name="senta_test")
senta_test.sentiment_classify(texts=["这部电影太差劲了"])
```
```cmd
hub run senta_test --input_text 这部电影太差劲了
```

## 策略

为了示例代码简单起见，我们使用一个非常简单的情感判断策略，当输入文本中带有`差劲`、`糟糕`时，则判断文本倾向为负向，否则为正向

## Module创建

### step 1. 创建必要的目录与文件

创建一个senta_test的目录，并在senta_test目录下分别创建`__init__.py`、`module.py`、`processor.py`、`vocab.list`，其中

|文件名|用途|
|-|-|
|__init__.py|空文件|
|module.py|主模块，提供Module的实现代码|
|processor.py|辅助模块，提供词表加载的方法|
|vocab.list|存放词表|

```cmd
➜  tree senta_test
senta_test/
├── vocab.list
├── __init__.py
├── module.py
└── processor.py
```
### step 2. 实现辅助模块processor

在processor.py中实现一个`load_vocab`接口用于读取词表
```python
def load_vocab(vocab_path):
    with open(vocab_path) as file:
        return file.read().split()
```

### step 3. 编写Module处理代码

第一步中创建的`module.py`文件为Module的入口代码所在，文件中必须包含一个继承了hub.Module的类存在。PaddleHub会在调用时自动创建一个该类的对象。

#### step 3_1. 引入必要的头文件
```python
import argparse
import os

import paddlehub as hub
from paddlehub.module.module import runnable, moduleinfo

from senta_test.processor import load_vocab
```
#### step 3_2. 定义SentaTest类
```python
@moduleinfo(
    name="senta_test",
    version="1.0.0",
    summary="This is a PaddleHub Module. Just for test.",
    author="anonymous",
    author_email="",
    type="nlp/sentiment_analysis",
)
class SentaTest(hub.Module):
    ...
```
#### step 3_3. 执行必要的初始化
```python
def _initialize(self):
    # add arg parser
    self.parser = argparse.ArgumentParser(
        description="Run the senta_test module.",
        prog='hub run senta_test',
        usage='%(prog)s',
        add_help=True)
    self.parser.add_argument(
        '--input_text', type=str, default=None, help="text to predict")
        
    # load word dict
    vocab_path = os.path.join(self.directory, "vocab.list")
    self.vocab = load_vocab(vocab_path)
```
#### step 3_4. 完善预测逻辑
```python
def sentiment_classify(self, texts):
    results = []
    for text in texts:
        sentiment = "positive"
        for word in self.vocab:
            if word in text:
                sentiment = "negative"
                break
        results.append({"text":text, "sentiment":sentiment})
            
    return results
```
#### step 3_5. 支持命令行调用
```python
@runnable
def run_cmd(self, argvs):
    args = self.parser.parse_args(argvs)
    texts = [args.input_text]
     return self.sentiment_classify(texts)
```
#### step 3_6. 支持serving调用

TODO

### 完整代码

* [module.py](./senta_test/module.py)

* [processor.py](./senta_test/module.py)

## 测试步骤

### 调用方法1
```shell
hub install senta_test
```

```python
import paddlehub as hub

senta_test = hub.Module(name="senta_test")
senta_test.check(texts=["这部电影一点都不好看"])
```

### 调用方法2
```python
import paddlehub as hub

senta_test = hub.Module(directory="senta_test/")
senta_test.check(texts=["这部电影一点都不好看"])
```

### 调用方法3
```python
from senta_test.module import SentaTest

SentaTest.check(texts=["这部电影一点都不好看"])
```

### 调用方法4
```shell
hub install senta_test
hub run senta_test --input_text "这部电影一点都不好看"
```