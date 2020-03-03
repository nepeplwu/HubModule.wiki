# 如何编写一个PaddleHub Module

假设我们准备编写一个用于做情感分析的PaddleHub Module，Module的名字叫做senta_test，版本为1.0.0

## 编写步骤

### step 1. 创建必要的目录与文件

首先创建一个senta_test的目录，目录中存在`__init__.py`和`module.py`文件
```cmd
➜  tree senta_test
senta_test/
├── assets
│   └── word.dic
├── __init__.py
├── module.py
└── processor.py
```

### step 2. 编写Module处理代码

上一步中创建的module文件为Module的入口代码所在，文件中必须包含一个继承了hub.Module的类存在。PaddleHub会在调用时自动创建一个该类的对象。
```python
import paddlehub as hub
from paddlehub.module.module import moduleinfo

def load_vocab(vocab_path):
    def load_vocab(vocab_path):
    with open(vocab_path) as file:
        return file.read().split()

@moduleinfo(
    name="senta_test",
    version="1.0.0",
    type="nlp/senti",
    summary="This is a PaddleHub Module. Just for test.",
    author="paddle",
    author_email=""
)
class SentaTest(hub.Module):
    def _initialize(self):
        # load word dict
        vocab_path = os.path.join(self.directory, "assets", "vocab.list")
        self.vocab = load_vocab(vocab_path)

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

### step 3. 支持命令行调用

如果想要一个PaddleHub Module支持命令行调用，则需要在Module中增加一个解析命令行参数并执行命令的方法，方法使用`runnable`修饰器进行修饰

```python
import argparse
import os

from paddlehub.module.module import runnable
...
class SentaTest(hub.Module):
    ...
    @runnable
    def run_cmd(self, argvs):
        # add arg parser
        self.parser = argparse.ArgumentParser(
            description="Run the senta_test module.",
            prog='hub run senta_test',
            usage='%(prog)s',
            add_help=True)
        self.parser.add_argument(
            '--input_text', type=str, default=None, help="text to predict")

        args = self.parser.parse_args(argvs)
        texts = [args.input_text]
        return self.sentiment_classify(texts)
```

### step 4. 支持serving调用

TODO

### 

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