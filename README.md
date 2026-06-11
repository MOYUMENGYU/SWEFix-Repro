# SWEFix-Repro

SWEFix-Repro 是一个基于 **Agentless** 的软件缺陷修复复现与改进项目，面向 **SWE-bench Lite** 真实仓库问题。项目保留“问题定位—补丁生成—补丁验证”的基本流程，并增加三项改进：自适应文件定位、候选补丁静态预检查和测试失败反馈重试。

## 主要功能

* 根据问题描述定位可疑文件、函数和代码行；
* 根据定位结果生成多个 `diff` 候选补丁；
* 使用回归测试和复现测试验证补丁；
* 根据定位一致性动态保留 3 个或 5 个候选文件；
* 在完整测试前过滤无法应用、语法错误和重复补丁；
* 在候选补丁全部失败时，根据测试日志进行一次受限重生成。

## 环境要求

* Python 3.11
* Git
* OpenAI 

## 安装

```bash
git clone https://github.com/MOYUMENGYU/SWEFix-Repro.git
cd SWEFix-Repro

conda create -n swefix python=3.11
conda activate swefix
pip install -r requirements.txt

export PYTHONPATH=$PYTHONPATH:$(pwd)
export OPENAI\\\_API\\\_KEY=<你的API密钥>
```

使用 Claude 模型时：

```bash
export ANTHROPIC\\\_API\\\_KEY=<你的API密钥>
```

## 数据集

项目使用 **SWE-bench Lite**：

```text
https://github.com/MOYUMENGYU/SWEFix-Repro/releases/download/untagged-d703e1d66a27a9909f77/swebench\\\_lite.zip
```

下载后解压到本地数据目录，并根据实际路径设置：

```bash
export PROJECT\\\_FILE\\\_LOC=<数据或仓库结构目录>
```

## 运行流程

```text
问题描述与代码仓库
        ↓
自适应文件定位
        ↓
函数与编辑位置定位
        ↓
候选补丁生成
        ↓
补丁静态预检查
        ↓
回归测试与复现测试
        ↓
失败反馈单轮重生成
        ↓
最终补丁选择
```

建议先通过 `--target\\\_id` 对单个 SWE-bench 实例进行测试，再逐步扩大运行范围。

## 核心目录

```text
SWEFix-Repro/
├── agentless/              # 定位、补丁生成和测试验证代码
├── classification/         # SWE-bench Lite 分类数据
├── get\\\_repo\\\_structure/     # 仓库结构预处理工具
├── results/                # 实验结果和运行日志
├── requirements.txt
├── README.md
└── LICENSE
```

