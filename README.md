[**简体中文**](https://github.com/chengshu228/Fault_Inverse_CNN/blob/main/README.md)　|　[English](https://github.com/chengshu228/Fault_Inverse_CNN/blob/main/README.en.md)

# 从地表三分量位移场反演断层参数

**输入一张 51 × 51 的观测网格，每个点包含三个位移分量，输出 9 个连续参数。** 项目把断层正演得到的位移场作为训练样本，比较卷积神经网络与全连接网络的反演方法。

[正演样本说明](code_station/说明.md) · [CNN 反演](main_CNN.py) · [BP 网络](main_BP.py) · [示例 CSV](x_new.csv) · [研究介绍](https://chengshu228.github.io/projects/fault/)

## 一组训练样本怎样产生

1. **定义震源与观测网格。** [inp.py](code_station/inp.py) 生成正演输入文件，[station.py](code_station/station.py) 处理观测点布局。
2. **计算地表位移。** 按[正演流程](code_station/说明.md)使用外部 EDCMP 程序计算位移，再用 [disp_csv.py](code_station/disp_csv.py) 和 [inp_csv.py](code_station/inp_csv.py) 整理输入与目标。
3. **配对样本。** [merge_data.py](merge_data.py) 和 [merge_input_data_mean.py](merge_input_data_mean.py) 展示合并方式。比较数据版本时需保持观测点顺序与参数顺序一致。
4. **学习反演映射。** [main_CNN.py](main_CNN.py) 取数组的 `[:, 2:5]` 三列，经缩放后重排成 `(N, 51, 51, 3)`，目标形状为 `(N, 9)`。

## 运行前需要补齐什么

随库的 `x_new.csv` 有 82 行、5 列，可用于检查列格式。一个完整的 51 × 51 网格需要 2,601 个有序观测点。主程序读取 `inputdata_mean.pkl` 和 `outputdata_mean.pkl`。完整配对训练集和外部正演环境需要自行准备，并修改脚本内的数据路径。仓库包含 VGG19 特征提取权重，不能直接用它完成断层参数预测。

[其他实验](others/)和 [GAN](GAN/) 可作为扩展阅读。根目录的 `predict.py` 是独立的数字图像示例，断层反演请从 `main_CNN.py` 阅读。

## 检查示例文件

在仓库根目录执行以下命令，对照实际行列数和完整网格所需点数。

```bash
python3 - <<'PY'
import csv
with open("x_new.csv", newline="") as f:
    rows = list(csv.reader(f))
print(len(rows), sorted({len(row) for row in rows}), 51 * 51)
PY
```

预期输出为 `82 [5] 2601`。
