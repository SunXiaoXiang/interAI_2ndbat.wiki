##  **部署 `InternLM2-Chat-1.8B` 模型进行智能对话**

在Intern Studio 中创建一个开发机，使用10%（30%或50%）算力，选择CUDA11.7-conda镜像

### 配置环境

```shell

# 1. 初始化环境
studio-conda -o internlm-base -t demo
# 与 studio-conda 等效的配置方案
# conda create -n demo python==3.10 -y
# conda activate demo
# conda install pytorch==2.0.1 torchvision==0.15.2 torchaudio==2.0.2 pytorch-cuda=11.7 -c pytorch -c nvidia

#2，进入新环境
conda activate demo

#3. 完成环境包安装
#pip install huggingface-hub==0.17.3
#pip install transformers==4.34 
#pip install psutil==5.9.8
#pip install accelerate==0.24.1
#pip install streamlit==1.32.2 
#pip install matplotlib==3.8.3 
#pip install modelscope==1.9.5
#pip install sentencepiece==0.1.99
pip install huggingface-hub==0.17.3 transformers==4.34 psutil==5.9.8 accelerate==0.24.1 streamlit==1.32.2  matplotlib==3.8.3 modelscope==1.9.5 sentencepiece==0.1.99


```



### **下载 `InternLM2-Chat-1.8B` 模型**

```shell

#按路径创建文件夹，并进入到对应文件目录中：
mkdir -p /root/demo
touch /root/demo/cli_demo.py
touch /root/demo/download_mini.py
cd /root/demo
```

编辑`/root/demo/download_mini.py` 文件，复制以下代码
```text
import os
from modelscope.hub.snapshot_download import snapshot_download

# 创建保存模型目录
os.system("mkdir /root/models")

# save_dir是模型保存到本地的目录
save_dir="/root/models"

snapshot_download("Shanghai_AI_Laboratory/internlm2-chat-1_8b", 
                  cache_dir=save_dir, 
                  revision='v1.1.0')

```

执行命令，下载模型参数文件：

```shell
python /root/demo/download_mini.py
```

### **2.3 运行 cli_demo**

编辑`/root/demo/cli_demo.py` 文件，复制以下代码：
```text
import torch
from transformers import AutoTokenizer, AutoModelForCausalLM


model_name_or_path = "/root/models/Shanghai_AI_Laboratory/internlm2-chat-1_8b"

tokenizer = AutoTokenizer.from_pretrained(model_name_or_path, trust_remote_code=True, device_map='cuda:0')
model = AutoModelForCausalLM.from_pretrained(model_name_or_path, trust_remote_code=True, torch_dtype=torch.bfloat16, device_map='cuda:0')
model = model.eval()

system_prompt = """You are an AI assistant whose name is InternLM (书生·浦语).
- InternLM (书生·浦语) is a conversational language model that is developed by Shanghai AI Laboratory (上海人工智能实验室). It is designed to be helpful, honest, and harmless.
- InternLM (书生·浦语) can understand and communicate fluently in the language chosen by the user such as English and 中文.
"""

messages = [(system_prompt, '')]

print("=============Welcome to InternLM chatbot, type 'exit' to exit.=============")

while True:
    input_text = input("\nUser  >>> ")
    input_text = input_text.replace(' ', '')
    if input_text == "exit":
        break

    length = 0
    for response, _ in model.stream_chat(tokenizer, input_text, messages):
        if response is not None:
            print(response[length:], flush=True, end="")
            length = len(response)


```

输入命令，执行 Demo 程序：

```shell
conda activate demo
python /root/demo/cli_demo.py
```

等待模型加载完成，键入内容示例：
```shell
请创作一个300字的小故事
```
![](https://github.com/SunXiaoXiang/interAI_2ndbat/blob/main/img/2/1.png)


##  **实战：部署实战营优秀作品 `八戒-Chat-1.8B` 模型**

### 3.1 **简单介绍 `八戒-Chat-1.8B`、`Chat-嬛嬛-1.8B`、`Mini-Horo-巧耳`（实战营优秀作品）**

`八戒-Chat-1.8B`、`Chat-嬛嬛-1.8B`、`Mini-Horo-巧耳` 均是在第一期实战营中运用 `InternLM2-Chat-1.8B` 模型进行微调训练的优秀成果。其中，`八戒-Chat-1.8B` 是利用《西游记》剧本中所有关于猪八戒的台词和语句以及 LLM API 生成的相关数据结果，进行全量微调得到的猪八戒聊天模型。作为 `Roleplay-with-XiYou` 子项目之一，`八戒-Chat-1.8B` 能够以较低的训练成本达到不错的角色模仿能力，同时低部署条件能够为后续工作降低算力门槛。

具体模型链接如下：

- **八戒-Chat-1.8B：[https://www.modelscope.cn/models/JimmyMa99/BaJie-Chat-mini/summary](https://www.modelscope.cn/models/JimmyMa99/BaJie-Chat-mini/summary)**
- **Chat-嬛嬛-1.8B：[https://openxlab.org.cn/models/detail/BYCJS/huanhuan-chat-internlm2-1_8b](https://openxlab.org.cn/models/detail/BYCJS/huanhuan-chat-internlm2-1_8b)**
- **Mini-Horo-巧耳：[https://openxlab.org.cn/models/detail/SaaRaaS/Horowag_Mini](https://openxlab.org.cn/models/detail/SaaRaaS/Horowag_Mini)**

### 3.2 **配置基础环境**

运行环境命令：

```shell
conda activate demo
```

使用 `git` 命令来获得仓库内的 Demo 文件：

```shell
cd /root/
git clone https://gitee.com/InternLM/Tutorial -b camp2
# git clone https://github.com/InternLM/Tutorial -b camp2
cd /root/Tutorial
```

### 3.3 **下载运行 Chat-八戒 Demo**

[](https://github.com/InternLM/Tutorial/blob/camp2/helloworld/hello_world.md#33-%E4%B8%8B%E8%BD%BD%E8%BF%90%E8%A1%8C-chat-%E5%85%AB%E6%88%92-demo)

在 `Web IDE` 中执行 `bajie_download.py`：

```shell
python /root/Tutorial/helloworld/bajie_download.py
```

待程序下载完成后，输入运行命令：

```shell
streamlit run /root/Tutorial/helloworld/bajie_chat.py --server.address 127.0.0.1 --server.port 6006
```

待程序运行的同时，对端口环境配置。我是用vcode remote链接到开发机，在做port映射转发。

打开 [http://127.0.0.1:6006](http://127.0.0.1:6006/) 后，等待加载完成即可进行对话，键入内容示例如下：

```
你好，请自我介绍
```

效果图如下：

![](https://github.com/SunXiaoXiang/interAI_2ndbat/blob/main/img/2/2.png)

## **实战：使用 `Lagent` 运行 `InternLM2-Chat-7B` 模型（开启 30% A100 权限后才可开启此章节）**

### 4.1 **初步介绍 Lagent 相关知识**

[](https://github.com/InternLM/Tutorial/blob/camp2/helloworld/hello_world.md#41-%E5%88%9D%E6%AD%A5%E4%BB%8B%E7%BB%8D-lagent-%E7%9B%B8%E5%85%B3%E7%9F%A5%E8%AF%86)

Lagent 是一个轻量级、开源的基于大语言模型的智能体（agent）框架，支持用户快速地将一个大语言模型转变为多种类型的智能体，并提供了一些典型工具为大语言模型赋能。

### 4.2 **配置基础环境（开启 30% A100 权限后才可开启此章节）**

打开 `Intern Studio` 界面，调节配置（30%以上GPU算力，必须在开发机关闭的条件下进行）
重新开启开发机，输入命令，开启 conda 环境：
```shell
conda activate demo
```

打开文件子路径
```shell
cd /root/demo
```

使用 git 命令下载 Lagent 相关的代码库
```shell
git clone https://gitee.com/internlm/lagent.git
# git clone https://github.com/internlm/lagent.git
cd /root/demo/lagent
git checkout 581d9fb8987a5d9b72bb9ebd37a95efd47d479ac
pip install -e . # 源码安装
```

### 4.3 **使用 `Lagent` 运行 `InternLM2-Chat-7B` 模型为内核的智能体**

打开 lagent 路径：

```shell
cd /root/demo/lagent
```

在 terminal 中输入指令，构造软链接快捷访问方式：

```shell
ln -s /root/share/new_models/Shanghai_AI_Laboratory/internlm2-chat-7b /root/models/internlm2-chat-7b
```

打开 `lagent` 路径下 `examples/internlm2_agent_web_demo_hf.py` 文件，并修改对应位置 (71行左右) 代码：
```shell
# 其他代码...
value='/root/models/internlm2-chat-7b'
# 其他代码...
```


运行下面命令时发现有缺少包
```shell
pip install transformers
pip install sentencepiece
pip install torch
pip install einops
pip install AutoTokenizer
pip install accelerate
pip install lagent
```

输入运行命令 - **点开 6006 链接后，大约需要 5 分钟完成模型加载：**

```shell
streamlit run /root/demo/lagent/examples/internlm2_agent_web_demo_hf.py --server.address 127.0.0.1 --server.port 6006
```

```shell
# 从本地使用 ssh 连接 studio 端口
# 将下方端口号 38374 替换成自己的端口号
ssh -CNg -L 6006:127.0.0.1:6006 root@ssh.intern-ai.org.cn -p 38374
```

再复制下方的密码，输入到 `password` 中，直接回车：

打开 [http://127.0.0.1:6006](http://127.0.0.1:6006/) 后，（会有较长的加载时间）勾上数据分析，其他的选项不要选择，进行计算方面的 Demo 对话，即完成本章节实战。
![](https://github.com/SunXiaoXiang/interAI_2ndbat/blob/main/img/2/3.png)

键入内容示例：

```
请解方程 2*X=1360 之中 X 的结果
```
部署情况

![](https://github.com/SunXiaoXiang/interAI_2ndbat/blob/main/img/2/4.png)

简单运算测试

![](https://github.com/SunXiaoXiang/interAI_2ndbat/blob/main/img/2/5.png)

## 5 **实战：实践部署 `浦语·灵笔2` 模型（开启 50% A100 权限后才可开启此章节）**

[](https://github.com/InternLM/Tutorial/blob/camp2/helloworld/hello_world.md#5-%E5%AE%9E%E6%88%98%E5%AE%9E%E8%B7%B5%E9%83%A8%E7%BD%B2-%E6%B5%A6%E8%AF%AD%E7%81%B5%E7%AC%942-%E6%A8%A1%E5%9E%8B%E5%BC%80%E5%90%AF-50-a100-%E6%9D%83%E9%99%90%E5%90%8E%E6%89%8D%E5%8F%AF%E5%BC%80%E5%90%AF%E6%AD%A4%E7%AB%A0%E8%8A%82)

### 5.1 **初步介绍 `XComposer2` 相关知识**

[](https://github.com/InternLM/Tutorial/blob/camp2/helloworld/hello_world.md#51-%E5%88%9D%E6%AD%A5%E4%BB%8B%E7%BB%8D-xcomposer2-%E7%9B%B8%E5%85%B3%E7%9F%A5%E8%AF%86)

`浦语·灵笔2` 是基于 `书生·浦语2` 大语言模型研发的突破性的图文多模态大模型，具有非凡的图文写作和图像理解能力，在多种应用场景表现出色，总结起来其具有：

- 自由指令输入的图文写作能力： `浦语·灵笔2` 可以理解自由形式的图文指令输入，包括大纲、文章细节要求、参考图片等，为用户打造图文并貌的专属文章。生成的文章文采斐然，图文相得益彰，提供沉浸式的阅读体验。
- 准确的图文问题解答能力：`浦语·灵笔2` 具有海量图文知识，可以准确的回复各种图文问答难题，在识别、感知、细节描述、视觉推理等能力上表现惊人。
- 杰出的综合能力： `浦语·灵笔2-7B` 基于 `书生·浦语2-7B` 模型，在13项多模态评测中大幅领先同量级多模态模型，在其中6项评测中超过 `GPT-4V` 和 `Gemini Pro`。
![](https://github.com/SunXiaoXiang/interAI_2ndbat/blob/main/img/2/6.png)

### 5.2 **配置基础环境（开启 50% A100 权限后才可开启此章节）**

[](https://github.com/InternLM/Tutorial/blob/camp2/helloworld/hello_world.md#52-%E9%85%8D%E7%BD%AE%E5%9F%BA%E7%A1%80%E7%8E%AF%E5%A2%83%E5%BC%80%E5%90%AF-50-a100-%E6%9D%83%E9%99%90%E5%90%8E%E6%89%8D%E5%8F%AF%E5%BC%80%E5%90%AF%E6%AD%A4%E7%AB%A0%E8%8A%82)

选用 `50% A100` 进行开发：

进入开发机，启动 `conda` 环境：

```shell
conda activate demo
# 补充环境包
pip install timm==0.4.12 sentencepiece==0.1.99 markdown2==2.4.10 xlsxwriter==3.1.2 gradio==4.13.0 modelscope==1.9.5
```

下载 **InternLM-XComposer 仓库** 相关的代码资源：

```shell
cd /root/demo
git clone https://gitee.com/internlm/InternLM-XComposer.git
# git clone https://github.com/internlm/InternLM-XComposer.git
cd /root/demo/InternLM-XComposer
git checkout f31220eddca2cf6246ee2ddf8e375a40457ff626
```

在 `terminal` 中输入指令，构造软链接快捷访问方式：

```shell
ln -s /root/share/new_models/Shanghai_AI_Laboratory/internlm-xcomposer2-7b /root/models/internlm-xcomposer2-7b
ln -s /root/share/new_models/Shanghai_AI_Laboratory/internlm-xcomposer2-vl-7b /root/models/internlm-xcomposer2-vl-7b
```

### 5.3 **图文写作实战（开启 50% A100 权限后才可开启此章节）**

[](https://github.com/InternLM/Tutorial/blob/camp2/helloworld/hello_world.md#53-%E5%9B%BE%E6%96%87%E5%86%99%E4%BD%9C%E5%AE%9E%E6%88%98%E5%BC%80%E5%90%AF-50-a100-%E6%9D%83%E9%99%90%E5%90%8E%E6%89%8D%E5%8F%AF%E5%BC%80%E5%90%AF%E6%AD%A4%E7%AB%A0%E8%8A%82)

继续输入指令，用于启动 `InternLM-XComposer`：

```shell
cd /root/demo/InternLM-XComposer
python /root/demo/InternLM-XComposer/examples/gradio_demo_composition.py  \
--code_path /root/models/internlm-xcomposer2-7b \
--private \
--num_gpus 1 \
--port 6006
```

待程序运行的同时，参考章节 3.3 部分对端口环境配置本地 `PowerShell` 。使用快捷键组合 `Windows + R`（Windows 即开始菜单键）打开指令界面，（Mac 用户打开终端即可）并输入命令，按下回车键：
```shell
# 从本地使用 ssh 连接 studio 端口
# 将下方端口号 38374 替换成自己的端口号
ssh -CNg -L 6006:127.0.0.1:6006 root@ssh.intern-ai.org.cn -p 38374
```

再复制下方的密码，输入到 `password` 中，直接回车：
打开 [http://127.0.0.1:6006](http://127.0.0.1:6006/) 实践效果如下图所示：
![](https://github.com/SunXiaoXiang/interAI_2ndbat/blob/main/img/2/7.png)


部署截图
![](https://github.com/SunXiaoXiang/interAI_2ndbat/blob/main/img/2/8.png)

运行截图
![](https://github.com/SunXiaoXiang/interAI_2ndbat/blob/main/img/2/9.png)




### 5.4 **图片理解实战（开启 50% A100 权限后才可开启此章节）**

[](https://github.com/InternLM/Tutorial/blob/camp2/helloworld/hello_world.md#54-%E5%9B%BE%E7%89%87%E7%90%86%E8%A7%A3%E5%AE%9E%E6%88%98%E5%BC%80%E5%90%AF-50-a100-%E6%9D%83%E9%99%90%E5%90%8E%E6%89%8D%E5%8F%AF%E5%BC%80%E5%90%AF%E6%AD%A4%E7%AB%A0%E8%8A%82)

根据附录 6.4 的方法，关闭并重新启动一个新的 `terminal`，继续输入指令，启动 `InternLM-XComposer2-vl`：

```shell
conda activate demo

cd /root/demo/InternLM-XComposer
python /root/demo/InternLM-XComposer/examples/gradio_demo_chat.py  \
--code_path /root/models/internlm-xcomposer2-vl-7b \
--private \
--num_gpus 1 \
--port 6006
```

打开 [http://127.0.0.1:6006](http://127.0.0.1:6006/) (上传图片后) 键入内容示例如下：

```
请分析一下图中内容
```

实践效果如下图所示：
![](https://github.com/SunXiaoXiang/interAI_2ndbat/blob/main/img/2/10.png)

作业截图
![](https://github.com/SunXiaoXiang/interAI_2ndbat/blob/main/img/2/11.png)