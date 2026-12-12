## 题面

**第 16 题**

设 H 是 G 的一个连通闭子群，使得 $T \cap H$ 是 H 的一个极大环面 S。设 $\lambda \in \mathrm{R}(\mathrm{H}, \mathrm{S})$；用 $\mathrm{R}(\lambda)$ 表示 $\mathrm{R}(\mathrm{G}, \mathrm{T})$ 中在 S 上的限制等于 $\lambda$ 的根组成的集合。

**a)** 证明 $\mathrm{R}(\lambda)$ 非空。

**b)** 设 $w \in \mathrm{W}_{\mathrm{H}}(\mathrm{S})$；证明存在元素 $\bar{w}$（属于 $\mathrm{W}_{\mathrm{G}}(\mathrm{T})$），使 $\mathrm{R}(w\lambda) = \bar{w}\mathrm{R}(\lambda)$（利用 §2 的习题 4）。

**c)** 设 $\mathrm{P}(\lambda)$ 是 $\mathrm{R}(\mathrm{G},\mathrm{T})$ 与 $\mathrm{X}(\mathrm{T})$ 中由 $\mathrm{R}(\lambda)$ 生成的子群之交。证明存在 G 的包含 T 的闭子群 $G_{\lambda}$，使 $\mathrm{P}(\lambda)=\mathrm{R}(\mathrm{G}_{\lambda},\mathrm{T})$。由此推出反射 $s_{\lambda}\in\mathrm{W}_{\mathrm{H}}(\mathrm{S})$ 是诸反射 $s_{\alpha}$（$\alpha\in\mathrm{P}(\lambda)$）之积在 S 上的限制。

**d)** 证明结点向量 $K_{\lambda} \in \mathrm{L}(\mathrm{S})$（对应于 $\lambda$）是诸 $K_{\alpha}$（$\alpha \in \mathrm{R}(\lambda)$）的一个整系数线性组合。

**e)** 设 $B_{H}$ 是 $R(H,S)$ 的一个基。证明 $R(\lambda)$ 包含于 $X(T)$ 中由诸 $R(\mu)$（$\mu \in B_{H}$）的并所生成的子群（证明具有所述性质的 $\lambda \in R(H,S)$ 组成的集合在所有 $s_{\mu}$（$\mu \in B_{H}$）下稳定，并利用 c)）。

## 解答

在结点计算中把 $K_\alpha$ 统一除以 $2\pi i$，把相应实结点记作 $\alpha^\vee$；结论乘回此因子即可。

**a)** $\mathfrak h_{\mathbb C}$ 的非零 $\lambda$ 根空间嵌入 $\mathfrak g_{\mathbb C}$ 的 $S$ 权 $\lambda$ 空间，后者是 $\bigoplus_{\alpha\in R(\lambda)}\mathfrak g_\alpha$，故 $R(\lambda)\ne\varnothing$。

**b)** 取 $w$ 在 $N_H(S)$ 中的代表。由 §2 习题 4，可以乘上 $Z_G(S)_0$ 中的元素使它正规化 $T$：它把 $T$ 送到 $Z_G(S)_0$ 的另一个极大环面。所得 $\bar w$ 在 $S$ 上仍作用为 $w$，故置换各限制纤维如题。

**c)** 置 $M_\lambda=\mathbb Z R(\lambda)$、$A_\lambda=\bigcap_{\chi\in M_\lambda}\ker \chi\subset T$，并取 $G_\lambda=Z_G(A_\lambda)_0$。角色格中取两次零化子回到原子格，故 $A_\lambda$ 上平凡的根正是 $P(\lambda)$。由 a) 的权空间分解及其负根式，$\mathfrak h_\lambda,\mathfrak h_{-\lambda}$ 和它们的括号都在 $\mathfrak g_\lambda$ 中（此处 $\mathfrak g_\lambda=L(G_\lambda)_{\mathbb C}$）。故相应秩一根子群 $S_\lambda^H$ 包含于 $G_\lambda$。取它正规化根环面的代表以实现 $s_\lambda$，再在 $G_\lambda$ 内作 b) 的调整，得到 $\bar s\in W(G_\lambda,T)$，在 $S$ 上作用为 $s_\lambda$。而此 Weyl 群由 $P(\lambda)$ 的诸反射生成。

**d)** 令 $D$ 是由 $R(\lambda)$ 的结点生成的整格。取归一化的 $x$ 在 $S$ 的实李代数中使 $\lambda(x)=1$。对 $\gamma\in P(\lambda)$，值 $\gamma(x)$ 等于整数 $j$ 当且仅当 $\gamma|_S=j\lambda$，因为 $P(\lambda)\subset M_\lambda$。给 $P(\lambda)$ 选取使简单根 $\beta$ 满足 $\beta(x)\ge0$ 的正系。每个取值 $1$ 的根是这个正系的正根，它的简单根展开不能用到取值大于 $1$ 的简单根。取值 $1$ 的各根组成 $R(\lambda)$ 并张成 $P(\lambda)$ 的线性空间，所以所有简单根的取值均为 $0$ 或 $1$。

若 $\beta(x)=0$，则 $s_\beta$ 置换 $R(\lambda)$，故保持 $D$；若 $\beta(x)=1$，则 $\beta^\vee\in D$，结点反射公式也表明 $s_\beta$ 保持 $D$。所以 $D$ 在整个 $W(G_\lambda,T)$ 下稳定。把 c) 的 $\bar s$ 写成简单反射之积，逐步展开 $x-\bar s x$；每一步是某个 Weyl 元作用下的 $x-s_\beta x=\beta(x)\beta^\vee$，因而都在 $D$。另一方面，在 $S$ 上有 $x-\bar s x=x-s_\lambda x=\lambda^\vee$。这就给出所求的整数线性组合。

**e)** 令 $M=\sum_{\mu\in B_H}\mathbb ZR(\mu)$。对 $\mu\in B_H$ 有 $P(\mu)\subset M$，其各根反射保持 $M$，因为反射只给任意角色减去该根的整数倍。由 b)、c) 选取的 $\bar s_\mu$ 因此把 $R(\lambda)\subset M$ 推为 $R(s_\mu\lambda)\subset M$。各简单根已具此性质，而每个根和某个简单根 Weyl 共轭。

---
