# Kronos

Kronos 是一个用于股票市场预测的深度学习模型，基于 Transformer 架构，专注于时间序列预测。

## 功能特性

- 支持多种时间周期的K线数据预测
- 基于Transformer的序列建模
- 支持A股、港股等多个市场
- 提供Web UI界面进行预测
- 支持模型微调和训练

## 目录结构

- `NeoQuasar/` - 预训练模型
- `examples/` - 示例代码
- `finetune/` - 模型微调代码
- `model/` - 模型定义
- `webui/` - Web界面
- `tests/` - 测试代码

## 安装

```bash
pip install -r requirements.txt
```

## 使用示例

### 预测示例

```python
from model.kronos import Kronos
import numpy as np

# 加载模型
model = Kronos.from_pretrained('NeoQuasar/Kronos-base')

# 准备输入数据 (batch_size, sequence_length, features)
input_data = np.random.rand(1, 100, 6)  # 6个特征：open, high, low, close, volume, amount

# 预测
output = model(input_data)
print(output)
```

## 数据格式

模型接受的K线数据格式为：

- `timestamps` - 时间戳 (YYYY/MM/DD HH:MM)
- `open` - 开盘价
- `close` - 收盘价
- `high` - 最高价
- `low` - 最低价
- `volume` - 成交量
- `amount` - 成交额

## 许可证

MIT License