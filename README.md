# SWEFix-Repro

SWEFix-Repro 是一个面向真实软件仓库缺陷修复的课程复现项目。本项目基于开源项目 **Agentless** 进行复现、运行流程梳理和工程化修改，主要用于在 **SWE-bench Lite** 与 **SWE-bench Verified** 上完成代码定位、候选补丁生成和补丁验证。

本项目不是从零重新提出算法。原始方法与主要代码来源已在文末注明；本人完成的工作主要包括：环境复现、流程整理、中文说明补充、运行命令简化、目录规范化，以及针对课程实验的配置调整。

## 1\. 主要功能

项目包含三个主要阶段：

1. **问题定位**：根据问题描述定位相关文件、类、函数和代码行。
2. **补丁生成**：在定位结果基础上生成多个候选补丁。
3. **补丁验证**：使用回归测试和复现测试筛选最终补丁。

项目支持：

* SWE-bench Lite
* SWE-bench Verified
* 单个缺陷实例测试
* 多线程批量运行
* OpenAI 与 Anthropic 模型接口

## 2\. 环境配置

```bash
git clone <你的GitHub仓库地址>
cd SWEFix-Repro

conda create -n swefix python=3.11
conda activate swefix
pip install -r requirements.txt

export PYTHONPATH=$PYTHONPATH:$(pwd)
export OPENAI\_API\_KEY=<你的API密钥>
```

使用 Claude 模型时，还需要设置：

```bash
export ANTHROPIC\_API\_KEY=<你的API密钥>
```

## 3\. 数据集

默认使用 SWE-bench Lite：

```text
https://huggingface.co/datasets/princeton-nlp/SWE-bench\_Lite
```

SWE-bench Verified：

```text
https://huggingface.co/datasets/princeton-nlp/SWE-bench\_Verified
```

项目运行时会根据数据集中的仓库地址和基础提交版本检出对应源码。为减少预处理时间，也可以使用 Agentless 发布的仓库结构缓存：

```text
https://github.com/OpenAutoCoder/Agentless/releases/tag/v1.5.0
```

解压后设置：

```bash
export PROJECT\_FILE\_LOC=<仓库结构缓存目录>
```

## 4\. 快速运行

创建结果目录：

```bash
mkdir -p results/swe-bench-lite
```

下面以 `django\_\_django-10914` 为例进行单个缺陷测试。

### 4.1 文件级定位

```bash
python agentless/fl/localize.py \\
  --file\_level \\
  --target\_id django\_\_django-10914 \\
  --output\_folder results/swe-bench-lite/file\_level \\
  --num\_threads 1 \\
  --skip\_existing
```

### 4.2 类和函数定位

```bash
python agentless/fl/localize.py \\
  --related\_level \\
  --target\_id django\_\_django-10914 \\
  --output\_folder results/swe-bench-lite/related\_elements \\
  --top\_n 3 \\
  --compress \\
  --compress\_assign \\
  --start\_file results/swe-bench-lite/file\_level/loc\_outputs.jsonl \\
  --num\_threads 1 \\
  --skip\_existing
```

### 4.3 编辑位置定位

```bash
python agentless/fl/localize.py \\
  --fine\_grain\_line\_level \\
  --target\_id django\_\_django-10914 \\
  --output\_folder results/swe-bench-lite/edit\_locations \\
  --top\_n 3 \\
  --compress \\
  --temperature 0.8 \\
  --num\_samples 4 \\
  --start\_file results/swe-bench-lite/related\_elements/loc\_outputs.jsonl \\
  --num\_threads 1 \\
  --skip\_existing
```

### 4.4 生成候选补丁

```bash
python agentless/repair/repair.py \\
  --loc\_file results/swe-bench-lite/edit\_locations/loc\_outputs.jsonl \\
  --output\_folder results/swe-bench-lite/repair \\
  --loc\_interval \\
  --top\_n 3 \\
  --context\_window 10 \\
  --max\_samples 10 \\
  --cot \\
  --diff\_format \\
  --gen\_and\_process \\
  --num\_threads 1
```

候选补丁和运行日志会保存到：

```text
results/swe-bench-lite/repair/
```

## 5\. 补丁验证

完整验证由两部分组成：

* **回归测试**：检查补丁是否破坏已有功能。
* **复现测试**：检查补丁是否解决问题描述中的原始缺陷。

主要脚本位于：

```text
agentless/test/run\_regression\_tests.py
agentless/test/select\_regression\_tests.py
agentless/test/generate\_reproduction\_tests.py
agentless/test/run\_reproduction\_tests.py
agentless/repair/rerank.py
```

完成测试后，可使用以下命令对补丁进行重新排序：

```bash
python agentless/repair/rerank.py \\
  --patch\_folder results/swe-bench-lite/repair \\
  --num\_samples 10 \\
  --deduplicate \\
  --regression \\
  --reproduction
```

最终结果通常保存为：

```text
all\_preds.jsonl
```

## 6\. 项目目录

```text
SWEFix-Repro/
├── agentless/            # 定位、补丁生成和测试验证代码
├── classification/       # SWE-bench Lite 分类与过滤数据
├── get\_repo\_structure/   # 仓库结构预处理工具
├── results/              # 本地实验结果和日志
├── requirements.txt      # Python依赖
├── README.md             # 项目说明
└── LICENSE               # 原项目许可证
```

## 7\. 本人复现与修改内容

本次课程项目中完成了以下工作：

* 在 Python 3.11 环境中重新配置并检查依赖；
* 整理代码定位、补丁生成和补丁验证的完整流程；
* 合并并精简原项目的两份使用说明；
* 增加中文课程项目说明和单实例运行示例；
* 统一结果目录和命令格式，方便记录实验日志；
* 对 SWE-bench Lite 的运行流程进行复现性检查；
* 保留原项目来源、许可证和数据集说明。

在报告或提交材料中，应将原作者公开结果与本人实际运行结果分开说明。只有本地真实运行得到的日志和结果，才能写作本人复现实验结果。

## 8\. 注意事项

* 完整运行 SWE-bench 需要较多磁盘空间、内存和时间。
* 批量调用闭源模型会产生接口费用，建议先使用 `--target\_id` 测试单个实例。
* 多线程运行前应确认机器资源是否足够。
* 测试通过不一定代表补丁语义完全正确，仍需人工检查补丁内容。
* 不建议将 API 密钥、完整模型日志或大体积仓库缓存直接提交到 GitHub。

