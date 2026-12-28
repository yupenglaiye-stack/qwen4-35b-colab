# Qwen4-35B-A3B Google Colab 一键部署

点击下方按钮直接在 Google Colab 中打开（无需手动下载上传）：

- **Google AI Pro / Colab Pro 高级版（L4 24GB / A100 40GB / 80GB）**
  [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yupenglaiye-stack/qwen4-35b-colab/blob/main/qwen4_35b_colab_pro.ipynb)

- **免费版 Colab T4（15GB 显存）**
  [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yupenglaiye-stack/qwen4-35b-colab/blob/main/qwen4_35b_colab_t4.ipynb)

## 使用说明（高级版）
1. 点击上方 **高级版 Open in Colab** 链接打开笔记本。
2. 顶部菜单：**代码执行程序 → 更改运行时类型 → 选 `L4 GPU`（最省算力单元）或 `A100 GPU` + 勾选 `高 RAM`**。
3. 依次运行：第 1 格（硬件检测）→ 第 2 格（可选挂载 5TB Google Drive 缓存模型）→ 路线 A（3.A → 4.A → 5.A 启动服务并打开内置 Web 聊天界面）。
4. 用完务必运行 **第 8 格**（或点「断开连接并删除运行时」）释放 GPU，避免空挂扣算力单元。
