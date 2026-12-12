## 题面

令 $(e_1, e_2, e_3)$ 为 $\mathbf{R}^3$ 的标准基。每个矩阵 $\sigma \in \mathbf{SO}(3, \mathbf{R})$，只要满足 $\sigma(e_3) \neq e_3$ 且 $\sigma(e_3) \neq -e_3$，都能唯一写成

$$
\begin{array}{l} \sigma (\varphi , \psi , \theta) = \\ \left( \begin{array}{c c c} \cos \varphi   \cos \psi - \sin \varphi   \sin \psi   \cos \theta & - \cos \varphi   \sin \psi - \sin \varphi   \cos \psi   \cos \theta & \sin \varphi   \sin \theta \\ \sin \varphi   \cos \psi + \cos \varphi   \sin \psi   \cos \theta & - \sin \varphi   \sin \psi + \cos \varphi   \cos \psi   \cos \theta & - \cos \varphi   \sin \theta \\ \sin \psi   \sin \theta & \cos \psi   \sin \theta & \cos \theta \end{array} \right), \end{array}
$$

其中 $0 < \theta < \pi$、$0 \leqslant \varphi < 2\pi$、$0 \leqslant \psi < 2\pi$（欧拉角）。证明 $\sin \theta d\theta d\varphi d\psi$ 是 $\mathbf{SO}(3, \mathbf{R})$ 上的 Haar 测度。（将齐性空间 $\mathbf{SO}(3, \mathbf{R}) / \mathbf{SO}(2, \mathbf{R})$ 与 $\mathbf{S}_2$ 识别，使用 Exer. 8 以及 §2 的 Th. 3。）

## 解答

令 $R_3(\alpha)$ 为绕 $e_3$ 的旋转，$R_1(\theta)$ 为绕 $e_1$ 的旋转。直接相乘得题给矩阵为
\[
\sigma(\varphi,\psi,\theta)=R_3(\varphi)R_1(\theta)R_3(\psi).
\]
其第三列为 $(\sin\varphi\sin\theta,-\cos\varphi\sin\theta,\cos\theta)$。在不等于两极时，第三坐标唯一确定 $0<\theta<\pi$，两个水平坐标唯一确定 $\varphi\bmod2\pi$。将 $R_3(\varphi)R_1(\theta)$ 去掉后，剩余旋转固定 $e_3$，恰唯一为 $R_3(\psi)$。这也证明覆盖与唯一性。

轨道映射 $\sigma\mapsto\sigma e_3$ 将商 $\mathrm{SO}(3)/\mathrm{SO}(2)$ 识别为球面。沿稳定子纤维的 Haar 测度是 $d\psi$，底部的不变测度为球面积。由上一题（或将高度 $\cos\theta$ 作变量），球面积在此坐标为 $\sin\theta\,d\theta\,d\varphi$。故商积分公式给 $\sin\theta\,d\theta\,d\varphi\,d\psi$ 为 Haar 测度。缺失的两极纤维零测，因为球面积在单点上为零。

---
