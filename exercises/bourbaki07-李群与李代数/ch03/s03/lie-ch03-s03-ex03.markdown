## 题面

**第 3 题**

设 E 是由 2 行 2 列复对称矩阵组成的复向量空间. 对所有 $s \in \mathbf{SL}(2, \mathbf{C})$, 定义 E 的自同构 $\varphi(s)$, 使 $\varphi(s).m = s.m.^t s$ .

**(a)** 证明 $\rho$ 是 $\mathbf{SL}(2, \mathbf{C})$ 的解析线性表示. 将 $\begin{pmatrix} a & b \\ b & c \end{pmatrix} \in \mathrm{E}$ 识别为 $(a, b, c) \in \mathbf{C}^3$ 后, $\rho\begin{pmatrix} \alpha & \beta \\ \gamma & \delta \end{pmatrix}$ 的矩阵为

$$
\left( \begin{array}{c c c} \alpha^ {2} & 2 \alpha \beta & \beta^ {2} \\ \alpha \gamma & \alpha \delta + \beta \gamma & \beta \delta \\ \gamma^ {2} & 2 \gamma \delta & \delta^ {2} \end{array} \right).
$$

**(b)** 证明 $m \mapsto \det(m)$ 是非退化二次型

$$
q (a, b, c) = a c - b ^ {2}
$$

在 E 上, 并且 $\rho$ 是从 $\mathbf{SL}(2,\mathbf{C})$ 到 $\mathbf{SO}(q)$ 的满射态射, 核为 $\{I, - I\}$ . (关于满射性, 注意 $\mathbf{SO}(q)$ 中一个元素的矩阵的第 1 列可表示为 $(\alpha^2,\alpha \gamma ,\gamma^2)$ 的形式, 第 3 列可表示为 $(\beta^2,\beta \delta ,\delta^2)$ 的形式, 其中 $\alpha^2\delta^2 +\beta^2\gamma^2 -2\alpha \gamma \beta \delta = 1$ . 然后注意, 在一个非各向同性平面上相同的 $\mathbf{SO}(q)$ 中两个元素彼此相等.)

**(c)** 推出复李群 $\mathbf{SO}(3, \mathbf{C})$ 同构于复李群 $\mathbf{SL}(2, \mathbf{C}) / \{I, -I\}$ .

## 解答

---
