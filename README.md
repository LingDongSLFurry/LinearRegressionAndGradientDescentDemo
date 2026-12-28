# GradLab · 线性回归与梯度下降步骤演示器

**损失曲面上的一个点，代表散点图里的一整条直线。** 每走一步，GradLab 都会同步更新参数位置、拟合直线和均方误差（MSE），让你看清一次梯度下降改变了什么。

[需求与设计](Project_Requirements_and_Design.md) · [两点手算](docs/requirements/optimizer.md) · [课堂演示](docs/requirements/demo.md) · [MIT 许可证](LICENSE)

![第 8 步的三维损失曲面、拟合直线和误差曲线，当前 MSE 为 3.0568](docs/desktop.png)

**[在线运行演示器](https://lingdongslfurry.github.io/LinearRegressionAndGradientDescentDemo/GradLab.html)** · [下载可离线运行的 HTML](https://github.com/LingDongSLFurry/LinearRegressionAndGradientDescentDemo/raw/refs/heads/main/GradLab.html)

在浏览器中打开在线版即可调节学习率、逐步回放和导出迭代记录。使用投影仪时，可以按 `F11` 切换全屏。

## 离线运行

1. 下载上方的单文件，或在本地仓库拉取最新 `main`，用新版 Edge、Chrome 或 Firefox 打开根目录的 [GradLab.html](GradLab.html)。程序包含运行所需的脚本和图标，无需安装依赖。
2. 打开后画面停在第 8 步。点击左下角的回转箭头回到第 0 步，再点击播放，或用“上一步”和“下一步”逐帧对照。
3. 拖动曲面旋转视角，切换到“等高线”观察橙色轨迹如何接近青绿色圆环标出的最优解。勾选“残差”，查看每个样本与直线之间的竖直距离。
4. 打开“迭代记录”，点击步号回看，也可以导出从第 0 步到当前步的 CSV 文件。

![等高线视图中的参数轨迹，右侧虚线标出观测值与预测值的差距](docs/contour.png)

## 用两个点核对第一步

选择 **两点手算**。样本为 $(0,1)$ 和 $(1,3)$，初始斜率和截距均为 0，学习率为 0.1。点击一次“下一步”，对照下表。

| 步数 | 斜率 w | 截距 b | 两个预测值 | MSE |
| ---: | ---: | ---: | --- | ---: |
| 0 | 0 | 0 | 0，0 | 5 |
| 1 | 0.3 | 0.4 | 0.4，0.7 | 2.825 |

将每个预测值与真实值的差平方，再取平均，就得到这条直线的均方误差。

$$
\mathrm{MSE}=\frac{1}{n}\sum_{i=1}^{n}(\hat y_i-y_i)^2
$$

第一步的两个预测值分别与真实值相差 0.6 和 2.3。因此 $(0.6^2+2.3^2)/2=2.825$，比起点下降了 **43.5%**。

## 比较不同学习率

在“参数设置”中恢复默认实验，保持 31 个正相关样本、初始直线 $\hat y=-0.85x-2.8$ 和 100 步上限不变。每次只调整学习率，把进度条拖到最右端，比较停止原因。

| 学习率 | 停止步数 | 最终 MSE | 观察结果 |
| ---: | ---: | ---: | --- |
| 0.005 | 100 | 2.7197 | 仍在下降，已达到步数上限 |
| 0.055 | 78 | 0.4900 | 稳定收敛 |
| 0.250 | 19 | 0.4900 | 斜率在最优值两侧交替，逐渐收敛 |
| 0.400 | 6 | 3292.5408 | 误差迅速增大，触发发散保护 |

这组样本没有完全落在同一条直线上，因此即使接近最优解，MSE 也大于零。更换数据后，适合的学习率也会改变。

## 在本地更新演示器

首次使用时，在终端中克隆仓库。

```bash
git clone https://github.com/LingDongSLFurry/LinearRegressionAndGradientDescentDemo.git
cd LinearRegressionAndGradientDescentDemo
```

已克隆仓库的同学在项目目录运行以下命令，再打开 `GradLab.html`。

```bash
git switch main
git pull --ff-only origin main
```

## 从独立的源码包构建

仓库提供已构建的单文件。若要修改或测试模块，请使用小组项目材料中的源码包。安装 Node.js 20 或更高版本及 npm，在源码包中包含 `package.json` 和 `package-lock.json` 的目录打开终端。首次下载依赖需要联网。

```bash
npm ci
npm test
npm run build
```

构建完成后打开根目录的 `GradLab.html`。修改源码后重新构建即可。

## 贡献者与分工

| 成员 | 负责内容 | 设计文档 |
| --- | --- | --- |
| 彭程 | 项目负责人，协调分工、汇总需求与集成 | [项目需求与设计](Project_Requirements_and_Design.md) |
| 董结缘 | 回归算法、样本生成与数值校验 | [梯度更新与手算](docs/requirements/optimizer.md) |
| 陈皓 | 三维曲面、参数轨迹与视角控制 | [损失曲面与参数轨迹](docs/requirements/landscape.md) |
| 王萧童 | 拟合图、损失曲线与回放控制 | [三图联动与操作规则](docs/requirements/controls.md) |
| 刘榆韩 | 测试用例、边界条件与验收 | [验收用例与判定标准](docs/requirements/validation.md) |
| 王宇 | 图文说明与课堂讲解 | [课堂演示设计](docs/requirements/demo.md) |

## 开源许可

本项目的原创内容采用 [MIT 许可证](LICENSE)。使用、修改或分发时，请保留版权声明和许可声明。第三方组件遵循各自的许可证。
