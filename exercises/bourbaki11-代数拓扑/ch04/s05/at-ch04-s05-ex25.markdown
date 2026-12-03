## 题面

置 $C = B_{2} \times [-1, 1]$。令 K 是 $R^{3}$ 的闭子空间，令 P 为它在映射 $(x, y, z) \mapsto (x, y)$ 下的像。假设存在有限集 I、点族 $(p_{i})_{i \in \mathrm{I}}$（点属于 $R^{2}$）、严格正实数族 $(r_{i})_{i \in \mathrm{I}}$ 以及自然数族 $(m_{i})_{i \in \mathrm{I}}$，满足以下性质，其中 $\varphi_{i}$ 表示从 $R^{3}$ 到 $R^{3}$ 的映射 $x \mapsto (p_{i}, 0) + r_{i}x$，并且 $C_{i} = \varphi_{i}(C)$：

- 各集合 $C_{i}$ 两两不交；

- 对每个 $i \in \mathrm{I}$，集合 $\mathrm{L}_i = \overline{\varphi}_i^{-1}(\mathrm{C}_i \cap \mathrm{K})$ 是练习 23 中定义的子空间 $\mathrm{L}$，若 $m_i = 0$，以及练习 24（其中置 $m = m_i$），若 $m_i \geqslant 1$。

- 集合 $\mathrm{K}' = \mathrm{K} - \bigcup_{i} (\mathring{\mathrm{C}}_i \cap \mathrm{K})$ 是有限族闭线段的并，且这些线段在平面 $\mathbf{R}^2 \times \{0\}$ 中两两不交。

令 $\mathrm{N} = (x_{\mathrm{N}}, y_{\mathrm{N}}, z_{\mathrm{N}})$ 和 $\mathrm{S} = (x_{\mathrm{S}}, y_{\mathrm{S}}, z_{\mathrm{S}})$ 为 $R^{3}$ 中满足 $z_{N} > \sup(r_{i})_{i \in I}$ 且 $z_{\mathrm{S}} < -\sup(r_{i})_{i \in I}$ 的点。

**a)** 称道路 $c$ 在 $\mathbf{R}^3-K$ 中且起点为 N、终点为 S 为直的，若存在相邻的道路 $c_1$ 和 $c_2$ 位于 $\mathbf{R}^2$ 中，使得 $c$ 是以下道路的拼接：$t \mapsto (c_1(t), z_{\mathrm{N}})$、$t \mapsto (c_1(1), (1 - t)z_{\mathrm{N}} + tz_{\mathrm{S}})$ 以及 $t \mapsto (c_2(t), z_{\mathrm{S}})$。

证明此时点 $c_1(1)$ 不属于 P；记 $A_c$ 为包含该点的 $\mathbf{R}^2 - \mathbf{P}$ 的道路连通分支。证明两条直道路 $c$ 和 $c'$ 严格同伦，当且仅当 $A_c = A_{c'}$。

对于 $\alpha$ 这个 $\mathbf{R}^2-\mathbf{P}$ 的道路连通分支，我们选取一条道路 $c(\alpha)$，其位于 $\mathbf{R}^2-\mathbf{K}$ 中，起点为 N、终点为 S，且为直道路，使得 $\mathrm{A}_{c(\alpha)} = \alpha$。

**b)** 设 $i \in I$ 满足 $m_{i} = 0$，且 $\overline{\varphi}_{i}^{-1}(K \cap C_{i})$ 是练习 23 中定义的集合 L；有 $\overline{\varphi}_{i}^{-1}(P \times \{0\} \cap C_{i}) = Q \times \{0\}$。对所有 $j \in Z/4Z$，令 $\alpha_{i,j}$ 为 $R^{2} - P$ 的道路连通分支，它包含 $\varphi_{i}$ 所映的连通分支 $A_{j}$，该分支属于 $B_{2} - P$。证明关系式 $[c(\alpha_{i,1})][c(\alpha_{i,4})]^{-1} = [c(\alpha_{i,2})][c(\alpha_{i,3})]^{-1}$ 在 $\pi_{1}(R^{3} - K, N)$ 中成立。

**c)** 令 $\omega$ 是 $\pi_0(\mathbf{R}^2-\mathbf{P})$ 中的元素。令 $\lambda_\omega\colon \mathrm{F}(\pi_0(\mathbf{R}^2-\mathbf{P}))\to \pi_1(\mathbf{R}^3-\mathbf{K},\mathbf{N})$ 为唯一的群同态，对于每个 $\alpha \in \pi_0(\mathbf{R}^2-\mathbf{P})$，它把元素 $x_\alpha$ 映为 $[c(\alpha)][c(\omega)]^{-1}$。

证明同态 $\lambda_{\omega}$ 是满射，其核是 $\mathrm{F}(\pi_0(\mathbf{R}^2 - \mathbf{P}))$ 的包含元素 $x_{\omega}$ 以及 $x_{\alpha_{i,1}}^{-1}x_{\alpha_{i,2}}x_{\alpha_{i,3}}^{-1}x_{\alpha_{i,4}}$（其中 $i \in \mathrm{I}$ 满足 $m_i = 0$）的最小正规子群。

**d)** 对于每条线段 $s$，它属于 $\pi_{0}(\mathrm{K}^{\prime})$，选取元素 $\alpha_{s}$ 和 $\alpha_{s}^{\prime}$，它们属于 $\pi_{0}(\mathbf{R}^{2}-\mathbf{P})$，使得 $R^{2}-P$ 中闭包包含 $s$ 的连通分支集合等于 $\{\alpha_{s},\alpha_{s}^{\prime}\}$。令 $\mu\colon\mathrm{F}(\pi_{0}(\mathrm{K}^{\prime}))\to\pi_{1}(\mathbf{R}^{3}-\mathbf{K},\mathbf{N})$ 为唯一的群同态，对于 $s\in\pi_{0}(\mathrm{K}^{\prime})$，它把元素 $x_{s}$ 映为 $[c(\alpha_{s})][c(\alpha_{s}^{\prime})]^{-1}$。证明 $\mu$ 是满射。对于 $i\in I$，其中 $m_{i}=0$，以及 $j\in\{1,2,3,4\}$，令 $s_{i,j}$ 为 $\pi_{0}(\mathrm{K}^{\prime})$ 中满足 $\varphi_{i}(a_{j})$ 与 $s_{i,j}$ 相交的唯一线段。证明存在元素 $u_{i},v_{i},w_{i}$，它们属于 $\{-1,1\}$，使得 $\mu(x_{s_{i,4}})=\mu(x_{s_{i,2}}^{w_{i}})$ 且 $\mu(x_{s_{i,3}})=\mu(x_{s_{i,2}}^{-u_{i}}x_{s_{i,1}}^{v_{i}}x_{s_{i,2}}^{u_{i}})$。证明 $\mu$ 的核是 $\mathrm{F}(\pi_{0}(\mathrm{K}^{\prime}))$ 的包含元素 $x_{s_{i,3}}x_{s_{i,2}}^{-u_{i}}x_{s_{i,1}}^{-v_{i}}x_{s_{i,2}}^{u_{i}}$ 和 $x_{s_{i,4}}x_{s_{i,2}}^{-w_{i}}$（对 $i\in I$）的最小正规子群。

**e)** Set

$$
k = \operatorname{Card} (\pi_ {0} (\mathrm{K})) - \operatorname{Card} (\{i \in \mathrm{I} \mid m _ {i} > 0 \}) + \frac {1}{2} \sum_ {i \in \mathrm{I}} m _ {i}.
$$

证明 $k \in N$。证明 $\pi_{1}(\mathbf{R}^{3} - \mathbf{K})$ 对其导出群的商同构于 $Z^{k}$。

## 解答

---
