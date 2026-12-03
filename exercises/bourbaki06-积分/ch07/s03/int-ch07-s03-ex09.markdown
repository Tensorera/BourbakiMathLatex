## 题面

令 $(e_1, e_2, e_3)$ 为 $\mathbf{R}^3$ 的标准基。每个矩阵 $\sigma \in \mathbf{SO}(3, \mathbf{R})$，只要满足 $\sigma(e_3) \neq e_3$ 且 $\sigma(e_3) \neq -e_3$，都能唯一写成

$$
\begin{array}{l} \sigma (\varphi , \psi , \theta) = \\ \left( \begin{array}{c c c} \cos \varphi   \cos \psi - \sin \varphi   \sin \psi   \cos \theta & - \cos \varphi   \sin \psi - \sin \varphi   \cos \psi   \cos \theta & \sin \varphi   \sin \theta \\ \sin \varphi   \cos \psi + \cos \varphi   \sin \psi   \cos \theta & - \sin \varphi   \sin \psi + \cos \varphi   \cos \psi   \cos \theta & - \cos \varphi   \sin \theta \\ \sin \psi   \sin \theta & \cos \psi   \sin \theta & \cos \theta \end{array} \right), \end{array}
$$

其中 $0 < \theta < \pi$、$0 \leqslant \varphi < 2\pi$、$0 \leqslant \psi < 2\pi$（欧拉角）。证明 $\sin \theta d\theta d\varphi d\psi$ 是 $\mathbf{SO}(3, \mathbf{R})$ 上的 Haar 测度。（将齐性空间 $\mathbf{SO}(3, \mathbf{R}) / \mathbf{SO}(2, \mathbf{R})$ 与 $\mathbf{S}_2$ 识别，使用 Exer. 8 以及 §2 的 Th. 3。）

## 解答

---
