# Sorting Algorithm Experiment

排序算法实验 - 比较冒泡排序、合并排序和快速排序的性能差异

## 📋 实验目的

本实验旨在通过实际测试，验证排序算法的时间复杂度理论分析结论，理解：
- 算法基本操作执行次数随输入规模的增长趋势
- 不同排序算法的时间复杂度特性
- 递归算法的子问题分解规律

## 🎯 实验任务

### 任务①：输入数据等价类分析
- 生成两组100个随机数，对比三个算法的比较操作次数
- 理解算法复杂度分析时输入数据等价类的含义

### 任务②：不同规模数据性能对比
- 测试数据规模：10, 100, 1000, 2000, 5000, 10000
- 记录并对比三种排序算法的比较操作次数
- 生成对比曲线图，分析增长率和渐进性态

### 任务③：递归子问题规模分析
- 记录合并排序和快速排序的子问题规模
- 分析递归深度和子问题分解规律

## 🚀 运行方式

```bash
# 直接运行主程序
python sorting_final.py
```

## 📊 生成的文件

| 文件 | 说明 |
|------|------|
| `sorting_results.csv` | 比较次数统计数据（可用Excel打开） |
| `sorting_comparison.png` | 比较次数对比图 |
| `sorting_comparison_log.png` | 对数坐标对比图 |
| `sorting_growth_rate.png` | 增长率对比图 |
| `subproblem_analysis.png` | 子问题分析图 |
| `subproblem_details.txt` | 子问题规模详细记录 |
| `experiment_report.txt` | 完整实验报告 |

## 📁 项目结构

```
├── sorting_final.py        # 主程序（包含所有实验任务）
├── sorting_results.csv     # 实验数据
├── *.png                   # 生成的图表文件
├── subproblem_details.txt  # 子问题分析数据
├── experiment_report.txt   # 实验报告
└── README.md               # 项目说明
```

## 📈 算法复杂度对比

| 算法 | 平均时间复杂度 | 最坏时间复杂度 | 空间复杂度 |
|------|--------------|--------------|-----------|
| 冒泡排序 | O(n²) | O(n²) | O(1) |
| 合并排序 | O(n log n) | O(n log n) | O(n) |
| 快速排序 | O(n log n) | O(n²) | O(log n) |

## 🛠️ 依赖

- Python 3.x
- matplotlib（可选，用于生成图表）

```bash
# 安装 matplotlib（如果需要生成图表）
pip install matplotlib
```

## 📝 实验结论

1. **冒泡排序**：比较次数接近 n²/2，二次增长，适用于小规模数据
2. **合并排序**：比较次数约为 n log n，线性对数增长，性能稳定
3. **快速排序**：平均比较次数约为 n log n，实际表现略差于理论值，但总体效率高

## 📄 许可证

MIT License
