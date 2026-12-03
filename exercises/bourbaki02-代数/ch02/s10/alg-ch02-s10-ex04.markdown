## 题面

设 A 为一个环，C 为其中心，B 为矩阵环 $\mathbf{M}_n(\mathbf{A}), \Delta$ 为由元素 $\alpha\beta - \beta\alpha$ （对 $\alpha \in \mathbf{A}, \beta \in \mathbf{A}$ ）生成的 A 的加法子群，D 为由矩阵 $XY - YX$ （对 $X \in \mathbf{B}, Y \in \mathbf{B}$ ）生成的 B 的加法子群； $\Delta$ 和 D 均为 C-模。对每个矩阵 $X = (\xi_{ij}) \in \mathbf{B}$ ，设 $\theta(X)$ 为元素 $\sum_{i=1}^{n} \bar{\xi}_{ij}$ （属于 A/ $\Delta$ ），其中对所有 $\alpha \in \mathbf{A}$ , $\bar{\alpha}$ 表示 $\alpha$ 模 $\Delta$ 的类。证明 $\theta$ 是 B 到 A/ $\Delta$ 上的一个满同态，其核等于 D，因而 B/D 作为 C-模同构于 A/ $\Delta$ 。（注意 D 包含矩阵 $\alpha E_{ij}$ 以及矩阵 $\alpha(E_{ii} - E_{jj})$ ，对 $\alpha \in \mathbf{A}$ 和 $i \neq j$ 。）

## 解答

题面求和下标应为 $\theta(X)=\sum_i\bar\xi_{ii}$。它是 $C$ 线性满射，因为可把任一代表放在左上角。又

$$
\operatorname{Tr}(XY-YX)=\sum_{i,j}(x_{ij}y_{ji}-y_{ji}x_{ij})\in\Delta,
$$

故 $D\subseteq\ker\theta$。对 $i\ne j$，有 $\alpha E_{ij}=[\alpha E_{ij},E_{jj}]$ 以及 $\alpha(E_{ii}-E_{jj})=[\alpha E_{ij},E_{ji}]$，其中括号表示加法换位子。模去 $D$ 后，可先消除非对角项，再把每项对角元素移到 $(1,1)$ 处。因此任何 $X$ 与 $\operatorname{Tr}(X)E_{11}$ 同类。若 $\theta(X)=0$，其迹是若干 $\alpha\beta-\beta\alpha$ 的加法和，而 $(\alpha\beta-\beta\alpha)E_{11}=[\alpha E_{11},\beta E_{11}]$。故 $X\in D$，给出所需核和同构。

---
