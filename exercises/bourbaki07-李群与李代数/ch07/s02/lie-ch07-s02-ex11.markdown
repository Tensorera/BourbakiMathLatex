## 题面

**第 11 题**

假定所有李代数及其上的模均在 $k$ 上有限维；从 §3 起，假定 $k$ 的特征为零。

设 $\mathfrak{h}$ 是一个 $\neq 0$ 的交换李代数，$P$ 是 $\mathfrak{h}^*$ 的包含 0 的有限子集。证明存在一个李代数 $\mathfrak{g}$ ，以 $\mathfrak{h}$ 为嘉当子代数，且使得 $\mathfrak{h}$ 在 $\mathfrak{g}$ 中的权集为 $P$ 。（把 $\mathfrak{g}$ 构造为 $\mathfrak{h}$ 与 $\mathfrak{h}$ -模 $V$ 的半直积，其中 V 是对应于 $P - \{0\}$ 中诸元素的一维模的直和，参见习题 7。）

$x$ 是 $\mathfrak{h}$ 中的元素，满足 $\mathfrak{h} = \mathfrak{g}^0(x)$ ，当且仅当 $x$ 不与 $\mathrm{P} - \{0\}$ 中任何元素正交。

## 解答

对每个 $\lambda\in P\setminus\{0\}$ 取一维模 $kv_\lambda$，令 $h\cdot v_\lambda=\lambda(h)v_\lambda$，并令 $V$ 是这些模的直和。构成半直积 $\mathfrak g=\mathfrak h\ltimes V$，则其伴随 $\mathfrak h$-模权空间恰为 $\mathfrak h$（零权）与各 $kv_\lambda$。特别 $V^0(\mathfrak h)=0$，由第 7 题得 $\mathfrak h$ 是 Cartan 子代数。对固定 $x\in\mathfrak h$，$\operatorname{ad}x$ 在各直线上的本征值是 $\lambda(x)$，所以广义零空间恰为 $\mathfrak h$ 当且仅当这些值全非零。

---
