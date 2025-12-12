# Ruok123-learning-2025
# README 模板（可自行修改）

## 项目名称：空气质量预测系统（示例）

### 1. 项目简介

本项目旨在利用公开空气质量数据构建基础的数据处理、可视化与简单预测模型，以训练数据分析与工程化能力。

### 2. 功能模块

* 数据加载与清洗
* 特征工程
* 可视化（折线图、分布图等）
* 简单模型（线性回归 / 决策树）
* 模型评估与可解释性输出

### 3. 技术栈

* Python 3.x
* pandas / numpy
* matplotlib / seaborn
* scikit-learn

### 4. 项目结构

```
project/
 ├── data/               # 数据集
 ├── src/
 │    ├── data_loader.py
 │    ├── preprocess.py
 │    ├── visualize.py
 │    ├── model.py
 │    └── main.py
 ├── README.md
 └── requirements.txt
```

---

# 空气质量项目代码骨架（Python）

```
# src/data_loader.py
import pandas as pd

def load_data(path: str) -> pd.DataFrame:
    return pd.read_csv(path)
```

```
# src/preprocess.py
import pandas as pd

def clean_data(df: pd.DataFrame) -> pd.DataFrame:
    df = df.dropna()
    return df
```

```
# src/visualize.py
import matplotlib.pyplot as plt

def plot_pm25(df):
    plt.figure()
    df['PM2.5'].plot()
    plt.title('PM2.5 Trend')
    plt.xlabel('Time')
    plt.ylabel('PM2.5')
    plt.show()
```

```
# src/model.py
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression

def train_model(df):
    X = df[['PM10', 'SO2', 'CO']]
    y = df['PM2.5']
    X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)
    model = LinearRegression()
    model.fit(X_train, y_train)
    score = model.score(X_test, y_test)
    return model, score
```

```
# src/main.py
from data_loader import load_data
from preprocess import clean_data
from visualize import plot_pm25
from model import train_model

def main():
    df = load_data("data/air.csv")
    df = clean_data(df)
    plot_pm25(df)
    model, score = train_model(df)
    print("Model R2 Score:", score)

if __name__ == "__main__":
    main()
```

---

# 蓝桥杯基础题训练包（精选基础题方向）

## A. 基础循环题

* 打印 1 到 n 的和
* 判断质数
* 九九乘法表

## B. 字符串基础题

* 统计字符串中某字符出现次数
* 判断回文字符串

## C. 数组题

* 数组最大值
* 数组前缀和

## D. 简单模拟

* 模拟日期加一天
* 小球弹跳高度计算

## E. 排序题

* 手写冒泡排序
* 手写选择排序

## F. 简单数学题

* 最大公约数（辗转相除法）
* 最小公倍数

（可根据比赛真题继续拓展）
