
## 先导 RAG技术概述

### RAG技术概述
RAG（retrieval augmented generation）是一种结合了检索（retrieval）和生成（generation）的技术，旨在通过利用外部知识库来增强大型语言模型（LLMs）的性能，通过检索与用户输入相关的信息片段，并结合这些信息来生成更准确、更丰富的回答。

通俗理解，RAG是一个搜索引擎，在外部知识库当中搜寻相关的内容，结合大语言模型的能力生成回答。最大的优点是帮助大模型处理知识密集型任务时遇到的挑战，可以解决外部记忆缺失的难题。

应用场景：问答系统、文本生成、信息检索、图片描述

![](https://github.com/SunXiaoXiang/interAI_2ndbat/blob/main/img/3/1.png)


### RAG工作原理

RAG由3个部分组成，Indexing索引、Retrieval检索、Generation生成

![](https://github.com/SunXiaoXiang/interAI_2ndbat/blob/main/img/3/2.png)

indexing索引：负责处理外部知识，将知识分割成chunk，编码成向量，存储在向量数据库中。
retrieval检索：负责接收用户问题，将问题编码成向量，在向量数据中找到与其最相关的文档内容（top-k chunks）。
generation生成：将检索到的内容和原始问题一起作为提示（prompt）输入到LLM中，生成最终的回答，返回给用户。

![](https://github.com/SunXiaoXiang/interAI_2ndbat/blob/main/img/3/3.png)


### vector-database(向量数据库）

![](https://github.com/SunXiaoXiang/interAI_2ndbat/blob/main/img/3/4.png)

数据存储：将数据集转化为固定长度的向量
相似性检索：根据用户的查询向量，使用向量数据库快速找出最相关的向量，通常使用余弦相似度、点乘或其他相似性度量来表示。检索结果根据相似性得分进行排序。
向量表示的优化：使用更好的编码、预训练模型等区句子嵌入或段落嵌入，直接关系到RAG的好坏。

### RAG工作流程示例
![](https://github.com/SunXiaoXiang/interAI_2ndbat/blob/main/img/3/6.png)

RAG的手段是，不断更新数据库，更好地回答问题

### RAG发展进程
![](https://github.com/SunXiaoXiang/interAI_2ndbat/blob/main/img/3/7.png)

### RAG常见优化方法
1. 嵌入优化embadding optimization：结合稀疏编码器、密集检索器来增强嵌入的性能
2. 索引优化indexing optimization:通过增强数据粒度、优化索引结构、增加源数据，来增强索引的质量
以上两种是通过增强向量数据库的质量来提升RAG的性能。
1. 查询优化 query optimization:查询扩展
2. 上下文管理 context curation:重排来减少上下文的冗余信息，例如可以使用小一点的语言模型，来检测不重要的标记
以上两种是RAG的前检索和后检索部分

3种检索优化方法：迭代检索 iterative retrieval、递归检索recursive retrieval、自适应检索adaptive retrieval

![](https://github.com/SunXiaoXiang/interAI_2ndbat/blob/main/img/3/8.png)


### RAG对比微调
RAG
1. 非参数记忆，利用外部知识库提供实时更新的信息。
2. 能够处理知识密集型任务，提供准确的事实性回答。
3. 通过检索增强，可以生成更多样化的内容。
   适用场景
1. 适用于需要结合最新信息和实时数据的任务:开放域问答、实时新闻摘要等。
2. 优势:动态知识更新，处理长尾知识问题。
3. 局限:依赖于外部知识库的质量和覆盖范围。依赖大模型能力。

Fine-tuning
1. 参数记忆，通过在特定任务数据上训练，模型可以更好地适应该任务。
2. 通常需要大量标注数据来进行有效微调
3. 微调后的模型可能过拟合，导致泛化能力下降。
    适用场景
1. 适用于数据可用且需要模型高度专业化的任务如特定领域的文本分类、情感分析、文本生成等。
2. 优势:模型性能针对特定任务优化。
3. 局限:需要大量的标注数据，且对新任务的适应性较差。

![](https://github.com/SunXiaoXiang/interAI_2ndbat/blob/main/img/3/9.png)

![](https://github.com/SunXiaoXiang/interAI_2ndbat/blob/main/img/3/10.png)

### 如何评价RAG技术

![](https://github.com/SunXiaoXiang/interAI_2ndbat/blob/main/img/3/11.png)

现有RAG模型的评估主要强调三个主要质量分数和四个基本能力，它们共同决定了RAG模型的两个主要目标的评估:检索和生成。
质量分数：上下文相关性（Context Relevance）、答案真实性（Answer Faithfulness）和答案相关性（Answer Relevance）。
四种能力：噪声鲁棒性（Noise Robustness）、负面拒绝（Negative Rejection）、信息集成（Information Integration）和反事实鲁棒性（Counterfactual Robustness）。

### RAG总结

![](https://github.com/SunXiaoXiang/interAI_2ndbat/blob/main/img/3/12.png)


## 茴香豆介绍

![](https://github.com/SunXiaoXiang/interAI_2ndbat/blob/main/img/3/13.png)

### 简介
茴香豆是基于大语言模型的领域知识助手，为群用户提供及时准确的技术支持和自动化问答服务，应用了RAG技术，无需训练任何模型，就可获得特定知识领域的复杂查询。

应用场景：智能客服，当群聊过多影响工作效率时，茴香豆可以提供自动化的问答支持，帮助维护者减轻负担

#### 核心特性
![](https://github.com/SunXiaoXiang/interAI_2ndbat/blob/main/img/3/14.png)

可以本地部署，聊天信息不上传，保障用户安全

#### 构建
![](https://github.com/SunXiaoXiang/interAI_2ndbat/blob/main/img/3/15.png)

茴香豆构建分为4个部分：

1.外部信息：比如产品规格表、价目表等实时更新的数据，支持markdown、word、txt、ppt格式的数据，支持示例来框定回答问题的范围
2.前端：问答助手读取用户提问和作答的平台，如微信群、discord等
3.大模型后端：支持调用大模型的API，如书生浦语、通义千问、GPT、Kimi等集成API工作的调用
4.茴香豆


#### 工作流

![](https://github.com/SunXiaoXiang/interAI_2ndbat/blob/main/img/3/16.png)

工作流分为三个部分：预处理（preprocess）、拒答工作流（rejection pipeline）、应答工作流（response pipeline）
1. 预处理（preprocess）:将用户的输入转化为合适的问询，进入拒答工作流
2. 拒答工作流（rejection pipeline）：对问题本身的分析与数据库中示例问题比较，来给出问题相关性（LLM scoring）的得分，来判断该问题是否要进入回答环节，如果确认是要回答的问题，就进入应答流程。我们通过调整LLM scoring的阈值，来设定回答助手是话痨还是话少
3. 应答工作流（response pipeline）：大模型生成回答返回给用户

![](https://github.com/SunXiaoXiang/interAI_2ndbat/blob/main/img/3/17.png)

完整工作流包括

应答工作流（response pipeline）：
茴香豆的信息来源包括：本地文件生成的向量数据库（text2vec）、网络检索（websearch）、知识图谱（knowledge graph）
综合多来源的信息，通过评分来控制内容筛选，调整输出内容的严谨性
混合语言模型模型（hybrid LLM Service）:可以使用本地的模型，也可以调用远端的模型
安全性检查：大模型检验、nlp检验、启用时间、信息撤回等

### 茴香豆部署
1.配置环境
InterStudio开发机，选30%以上算力，CUDA11.7的版本。

从官方环境复制运行 InternLM 的基础环境，命名为 `InternLM2_Huixiangdou`，在命令行模式下运行：

```shell
studio-conda -o internlm-base -t InternLM2_Huixiangdou

```

激活 `InternLM2_Huixiangdou` _**python**_ 虚拟环境:

```shell
conda activate InternLM2_Huixiangdou
```

2.下载模型文件
复制茴香豆所需模型文件，为了减少下载和避免 **HuggingFace** 登录问题，所有作业和教程涉及的模型都已经存放在 `Intern Studio` 开发机共享文件中。本教程选用 **InternLM2-Chat-7B** 作为基础模型。

```shell
# 创建模型文件夹
cd /root && mkdir models

# 复制BCE模型
ln -s /root/share/new_models/maidalun1020/bce-embedding-base_v1 /root/models/bce-embedding-base_v1
ln -s /root/share/new_models/maidalun1020/bce-reranker-base_v1 /root/models/bce-reranker-base_v1

# 复制大模型参数（下面的模型，根据作业进度和任务进行**选择一个**就行）
ln -s /root/share/new_models/Shanghai_AI_Laboratory/internlm2-chat-7b /root/models/internlm2-chat-7b
```

3.下载安装茴香豆

安装茴香豆运行所需依赖。

```shell
# 安装 python 依赖
# pip install -r requirements.txt

pip install protobuf==4.25.3 accelerate==0.28.0 aiohttp==3.9.3 auto-gptq==0.7.1 bcembedding==0.1.3 beautifulsoup4==4.8.2 einops==0.7.0 faiss-gpu==1.7.2 langchain==0.1.14 loguru==0.7.2 lxml_html_clean==0.1.0 openai==1.16.1 openpyxl==3.1.2 pandas==2.2.1 pydantic==2.6.4 pymupdf==1.24.1 python-docx==1.1.0 pytoml==0.1.21 readability-lxml==0.8.1 redis==5.0.3 requests==2.31.0 scikit-learn==1.4.1.post1 sentence_transformers==2.2.2 textract==1.6.5 tiktoken==0.6.0 transformers==4.39.3 transformers_stream_generator==0.0.5 unstructured==0.11.2

## 因为 Intern Studio 不支持对系统文件的永久修改，在 Intern Studio 安装部署的同学不建议安装 Word 依赖，后续的操作和作业不会涉及 Word 解析。
## 想要自己尝试解析 Word 文件的同学，uncomment 掉下面这行，安装解析 .doc .docx 必需的依赖
# apt update && apt -y install python-dev python libxml2-dev libxslt1-dev antiword unrtf poppler-utils pstotext tesseract-ocr flac ffmpeg lame libmad0 libsox-fmt-mp3 sox libjpeg-dev swig libpulse-dev
```

从茴香豆官方仓库下载茴香豆。

```shell
cd /root
# 克隆代码仓库
git clone https://github.com/internlm/huixiangdou && cd huixiangdou
git checkout b9bc427
```

茴香豆工具在 `Intern Studio` 开发机的安装工作结束。如果部署在自己的服务器上，参考上节课模型下载内容或本节 [3.4 配置文件解析](https://github.com/InternLM/Tutorial/blob/camp2/huixiangdou/readme.md#34-%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6%E8%A7%A3%E6%9E%90) 部分内容下载模型文件。

### 使用茴香豆搭建RAG助手
#### 修改配置文件
用已下载模型的路径替换 `/root/huixiangdou/config.ini` 文件中的默认模型，需要修改 3 处模型地址，分别是:

命令行输入下面的命令，修改用于向量数据库和词嵌入的模型

```shell
sed -i '6s#.*#embedding_model_path = "/root/models/bce-embedding-base_v1"#' /root/huixiangdou/config.ini

```

用于检索的重排序模型

```shell
sed -i '7s#.*#reranker_model_path = "/root/models/bce-reranker-base_v1"#' /root/huixiangdou/config.ini
```

和本次选用的大模型

```shell
sed -i '29s#.*#local_llm_path = "/root/models/internlm2-chat-7b"#' /root/huixiangdou/config.ini
```

修改好的配置文件应该如下图所示：

[![](https://github.com/InternLM/Tutorial/raw/camp2/huixiangdou/imgs/model_path.png)](https://github.com/InternLM/Tutorial/blob/camp2/huixiangdou/imgs/model_path.png)

配置文件具体含义和更多细节参考 [3.4 配置文件解析](https://github.com/InternLM/Tutorial/blob/camp2/huixiangdou/readme.md#34-%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6%E8%A7%A3%E6%9E%90)。

#### 创建知识库

本示例中，使用 **InternLM** 的 **Huixiangdou** 文档作为新增知识数据检索来源，在不重新训练的情况下，打造一个 **Huixiangdou** 技术问答助手。

首先，下载 **Huixiangdou** 语料：

```shell
cd /root/huixiangdou && mkdir repodir

git clone https://github.com/internlm/huixiangdou --depth=1 repodir/huixiangdou

```

提取知识库特征，创建向量数据库。数据库向量化的过程应用到了 **LangChain** 的相关模块，默认嵌入和重排序模型调用的网易 **BCE 双语模型**，如果没有在 `config.ini` 文件中指定本地模型路径，茴香豆将自动从 **HuggingFace** 拉取默认模型。

除了语料知识的向量数据库，茴香豆建立接受和拒答两个向量数据库，用来在检索的过程中更加精确的判断提问的相关性，这两个数据库的来源分别是：

- 接受问题列表，希望茴香豆助手回答的示例问题
    - 存储在 `huixiangdou/resource/good_questions.json` 中
- 拒绝问题列表，希望茴香豆助手拒答的示例问题
    - 存储在 `huixiangdou/resource/bad_questions.json` 中
    - 其中多为技术无关的主题或闲聊
    - 如："nihui 是谁", "具体在哪些位置进行修改？", "你是谁？", "1+1"

运行下面的命令，增加茴香豆相关的问题到接受问题示例中：

```shell
cd /root/huixiangdou
mv resource/good_questions.json resource/good_questions_bk.json

echo '[
    "mmpose中怎么调用mmyolo接口",
    "mmpose实现姿态估计后怎么实现行为识别",
    "mmpose执行提取关键点命令不是分为两步吗，一步是目标检测，另一步是关键点提取，我现在目标检测这部分的代码是demo/topdown_demo_with_mmdet.py demo/mmdetection_cfg/faster_rcnn_r50_fpn_coco.py checkpoints/faster_rcnn_r50_fpn_1x_coco_20200130-047c8118.pth   现在我想把这个mmdet的checkpoints换位yolo的，那么应该怎么操作",
    "在mmdetection中，如何同时加载两个数据集，两个dataloader",
    "如何将mmdetection2.28.2的retinanet配置文件改为单尺度的呢？",
    "1.MMPose_Tutorial.ipynb、inferencer_demo.py、image_demo.py、bottomup_demo.py、body3d_pose_lifter_demo.py这几个文件和topdown_demo_with_mmdet.py的区别是什么，\n2.我如果要使用mmdet是不是就只能使用topdown_demo_with_mmdet.py文件，",
    "mmpose 测试 map 一直是 0 怎么办？",
    "如何使用mmpose检测人体关键点？",
    "我使用的数据集是labelme标注的，我想知道mmpose的数据集都是什么样式的，全都是单目标的数据集标注，还是里边也有多目标然后进行标注",
    "如何生成openmmpose的c++推理脚本",
    "mmpose",
    "mmpose的目标检测阶段调用的模型，一定要是demo文件夹下的文件吗，有没有其他路径下的文件",
    "mmpose可以实现行为识别吗，如果要实现的话应该怎么做",
    "我在mmyolo的v0.6.0 (15/8/2023)更新日志里看到了他新增了支持基于 MMPose 的 YOLOX-Pose，我现在是不是只需要在mmpose/project/yolox-Pose内做出一些设置就可以，换掉demo/mmdetection_cfg/faster_rcnn_r50_fpn_coco.py 改用mmyolo来进行目标检测了",
    "mac m1从源码安装的mmpose是x86_64的",
    "想请教一下mmpose有没有提供可以读取外接摄像头，做3d姿态并达到实时的项目呀？",
    "huixiangdou 是什么？",
    "使用科研仪器需要注意什么？",
    "huixiangdou 是什么？",
    "茴香豆 是什么？",
    "茴香豆 能部署到微信吗？",
    "茴香豆 怎么应用到飞书",
    "茴香豆 能部署到微信群吗？",
    "茴香豆 怎么应用到飞书群",
    "huixiangdou 能部署到微信吗？",
    "huixiangdou 怎么应用到飞书",
    "huixiangdou 能部署到微信群吗？",
    "huixiangdou 怎么应用到飞书群",
    "huixiangdou",
    "茴香豆",
    "茴香豆 有哪些应用场景",
    "huixiangdou 有什么用",
    "huixiangdou 的优势有哪些？",
    "茴香豆 已经应用的场景",
    "huixiangdou 已经应用的场景",
    "huixiangdou 怎么安装",
    "茴香豆 怎么安装",
    "茴香豆 最新版本是什么",
    "茴香豆 支持哪些大模型",
    "茴香豆 支持哪些通讯软件",
    "config.ini 文件怎么配置",
    "remote_llm_model 可以填哪些模型?"
]' > /root/huixiangdou/resource/good_questions.json

```

再创建一个测试用的问询列表，用来测试拒答流程是否起效：

```shell
cd /root/huixiangdou

echo '[
"huixiangdou 是什么？",
"你好，介绍下自己"
]' > ./test_queries.json

```

在确定好语料来源后，运行下面的命令，创建 RAG 检索过程中使用的向量数据库：

```shell
# 创建向量数据库存储目录
cd /root/huixiangdou && mkdir workdir 

# 分别向量化知识语料、接受问题和拒绝问题中后保存到 workdir
python3 -m huixiangdou.service.feature_store --sample ./test_queries.json

```

向量数据库的创建需要等待一小段时间，过程约占用 1.6G 显存。

完成后，**Huixiangdou** 相关的新增知识就以向量数据库的形式存储在 `workdir` 文件夹下。

检索过程中，茴香豆会将输入问题与两个列表中的问题在向量空间进行相似性比较，判断该问题是否应该回答，避免群聊过程中的问答泛滥。确定的回答的问题会利用基础模型提取关键词，在知识库中检索 `top K` 相似的 `chunk`，综合问题和检索到的 `chunk` 生成答案。
#### ### 运行茴香豆知识助手

我们已经提取了知识库特征，并创建了对应的向量数据库。现在，让我们来测试一下效果：

命令行运行：

```shell
# 填入问题
sed -i '74s/.*/    queries = ["huixiangdou 是什么？", "茴香豆怎么部署到微信群", "今天天气怎么样？"]/' /root/huixiangdou/huixiangdou/main.py

# 运行茴香豆
cd /root/huixiangdou/
python3 -m huixiangdou.main --standalone

```

RAG 技术的优势就是非参数化的模型调优，这里使用的仍然是基础模型 `InternLM2-Chat-7B`， 没有任何额外数据的训练。面对同样的问题，我们的**茴香豆技术助理**能够根据我们提供的数据库生成准确的答案：

[![](https://github.com/InternLM/Tutorial/raw/camp2/huixiangdou/imgs/huixiangdou.png)](https://github.com/InternLM/Tutorial/blob/camp2/huixiangdou/imgs/huixiangdou.png)

[![](https://github.com/InternLM/Tutorial/raw/camp2/huixiangdou/imgs/install.png)](https://github.com/InternLM/Tutorial/blob/camp2/huixiangdou/imgs/install.png)

`InternLM2-Chat-7B` 的关于 `huixiangdou` 问题的原始输出：

[![](https://github.com/InternLM/Tutorial/raw/camp2/huixiangdou/imgs/internlm27b.png)](https://github.com/InternLM/Tutorial/blob/camp2/huixiangdou/imgs/internlm27b.png)

到此我们就完成了一个 茴香豆知识助手 的服务器端部署（基础作业）的全部内容。

### 作业 （使用茴香豆搭建RAG助手）

 按照教程修改配置文件
![](https://github.com/SunXiaoXiang/interAI_2ndbat/blob/main/img/3/18.png)

创建知识库
添加问题到接受问题示范中
```shell
cd /root/huixiangdou

#备份json文件
mv resource/good_questions.json resource/good_questions_bk.json

#输出json
echo '[
    "mmpose中怎么调用mmyolo接口",
    "remote_llm_model 可以填哪些模型?"
]' > /root/huixiangdou/resource/good_questions.json

```

创建一个测试，看拒答流程是否有效
```shell
cd /root/huixiangdou
 
echo '[
"huixiangdou 是什么？",
"你好，介绍下自己"
]' > ./test_queries.json
```

创建RAG检索使用的向量数据库
```shell
# 创建向量数据库存储目录
cd /root/huixiangdou && mkdir workdir 
 
# 分别向量化知识语料、接受问题和拒绝问题中后保存到 workdir
python3 -m huixiangdou.service.feature_store --sample ./test_queries.json
```

```shell
#提示缺失，安装duckduckgo包
pip install duckduckgo_search
```

完成后，**Huixiangdou** 相关的新增知识就以向量数据库的形式存储在 `workdir` 文件夹下。

```bash
find ./workdir -type f
```

看下workdir下的文件
![](https://github.com/SunXiaoXiang/interAI_2ndbat/blob/main/img/3/19.png)

运行茴香豆知识助手
我们已经提取了知识库特征，并创建了对应的向量数据库。测试一下效果：

命令行运行：
```shell

# 填入问题
sed -i '74s/.*/    queries = ["huixiangdou 是什么？", "茴香豆怎么部署到微信群", "今天天气怎么样？"]/' /root/huixiangdou/huixiangdou/main.py
 
# 运行茴香豆
cd /root/huixiangdou/
python3 -m huixiangdou.main --standalone
```

```
queries = ["huixiangdou 是什么？", "茴香豆怎么部署到微信群", "今天天气怎么样？"]
```

效果比对
![](https://github.com/SunXiaoXiang/interAI_2ndbat/blob/main/img/3/20.png)

![](https://github.com/SunXiaoXiang/interAI_2ndbat/blob/main/img/3/21.png)

退出茴香豆的环境，回到**`InternLM2-Chat-1.8B`**模型中看下：

```cobol
conda activate demopython /root/demo/cli_demo.py
```

![](https://github.com/SunXiaoXiang/interAI_2ndbat/blob/main/img/3/22.png)

基础模型并不知道额外的茴香豆知识，而茴香豆助手可以根据上传的数据库生成准确的答案。

## 在茴香豆Web版创建自己领域的知识问答助手

![](https://github.com/SunXiaoXiang/interAI_2ndbat/blob/main/img/3/23.png)
![](https://github.com/SunXiaoXiang/interAI_2ndbat/blob/main/img/3/24.png)
![](https://github.com/SunXiaoXiang/interAI_2ndbat/blob/main/img/3/25.png)
![](https://github.com/SunXiaoXiang/interAI_2ndbat/blob/main/img/3/26.png)
![](https://github.com/SunXiaoXiang/interAI_2ndbat/blob/main/img/3/27.png)