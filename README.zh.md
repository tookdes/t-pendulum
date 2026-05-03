# T 型摆 — 混沌运动模拟器

[English](README.md)

基于 Three.js 的 **T 型摆**（复合双摆变体）3D 交互模拟。通过拉格朗日力学 + RK4 积分实时演示确定性混沌。

提供两种模式：

| 模式 | 轴心位置 | 说明 |
|------|---------|------|
| **T 型摆** | 黄金分割偏移（距一端 ≈ 0.382） | 每根杆在轴心两侧均有延伸，复现实物桌面摆件的形态 |
| **经典双摆** | 杆的端点 | 标准复合双摆，每根杆绕一端旋转 |

两种模式共享同一组广义运动方程——仅轴心偏移参数不同。

## 物理建模

### 系统描述

两根均匀刚性杆，质量分别为 \(m_1, m_2\)，长度分别为 \(L_1, L_2\)。

- **杆 1** 在距顶端 \(f\) 处的固定支点上旋转。
- **杆 2** 在杆 1 底端处旋转，其自身轴心同样位于距顶端 \(f\) 处。

广义坐标为 \(\theta_1, \theta_2\)——各杆与竖直向下方向的夹角。

### 导出量

| 符号 | 定义 | 含义 |
|------|------|------|
| \(c_i\) | \((0.5 - f) L_i\) | 轴心到质心的距离（正值 = 质心在轴心下方） |
| \(b_1\) | \((1 - f) L_1\) | 杆 1 轴心到其底端的距离（= 两杆连接点） |
| \(I_i^{\text{piv}}\) | \(m_i\left(c_i^2 + \frac{L_i^2}{12}\right)\) | 绕轴心的转动惯量（平行轴定理） |

**T 型摆**取 \(f = 1 - \varphi \approx 0.382\)，其中 \(\varphi = \frac{1+\sqrt{5}}{2} - 1\) 为黄金比例共轭值。

**经典双摆**取 \(f = 0\)。

### 拉格朗日量

动能：

\[
T = \frac{1}{2}A\,\dot\theta_1^2 + \frac{1}{2}B\,\dot\theta_2^2 + C\cos(\theta_1 - \theta_2)\,\dot\theta_1\,\dot\theta_2
\]

势能：

\[
V = -G_1 \cos\theta_1 - G_2 \cos\theta_2
\]

其中：

\[
A = I_1^{\text{piv}} + m_2 b_1^2, \qquad
B = I_2^{\text{piv}}, \qquad
C = m_2 b_1 c_2
\]

\[
G_1 = (m_1 c_1 + m_2 b_1)\,g, \qquad
G_2 = m_2 c_2\,g
\]

### 运动方程

由 Euler-Lagrange 方程得到关于角加速度 \(\ddot\theta_1, \ddot\theta_2\) 的 2×2 耦合线性方程组：

\[
\begin{pmatrix} A & C\cos\Delta \\ C\cos\Delta & B \end{pmatrix}
\begin{pmatrix} \ddot\theta_1 \\ \ddot\theta_2 \end{pmatrix}
=
\begin{pmatrix} -C\sin\Delta\;\dot\theta_2^2 - G_1\sin\theta_1 \\
                 C\sin\Delta\;\dot\theta_1^2 - G_2\sin\theta_2 \end{pmatrix}
\]

其中 \(\Delta = \theta_1 - \theta_2\)。通过克莱默法则求解：

\[
\det = AB - C^2\cos^2\Delta
\]

\[
\ddot\theta_1 = \frac{B\,F_1 - C\cos\Delta\,F_2}{\det}, \qquad
\ddot\theta_2 = \frac{A\,F_2 - C\cos\Delta\,F_1}{\det}
\]

### 数值积分

采用四阶龙格-库塔法（RK4），以 0.5ms 固定时间步长推进状态向量 \((\theta_1, \theta_2, \dot\theta_1, \dot\theta_2)\)。每个动画帧执行多个子步，将模拟精度与帧率解耦。

## 运行方式

```bash
npm install
npm run dev       # 开发服务器（热更新）
npm run build     # 生产构建 → dist/
npm run preview   # 预览生产构建
```

## 功能

- Three.js 实时 3D 可视化
- OrbitControls — 拖拽旋转、滚轮缩放、右键平移
- T 型摆 / 经典双摆模式切换
- 可调初始角度 θ₁, θ₂
- 模拟速度控制（0.1× – 3×）
- 播放 / 暂停 / 重置
- 杆 2 底端运动轨迹可视化

## 许可

MIT
