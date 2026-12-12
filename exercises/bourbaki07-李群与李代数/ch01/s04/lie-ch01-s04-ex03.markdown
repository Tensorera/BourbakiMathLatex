## 题面

**第 3 题**

第 4 节的约定除非另有说明均有效。

**(a)** 令$\mathfrak{g}$为幂零李代数，$\mathfrak{z}$为其中心，$\mathfrak{b}$为$\mathfrak{g}$的非零理想。证明$\mathfrak{z} \cap \mathfrak{b} \neq \{0\}$。（将$\mathfrak{b}$通过伴随表示视为$\mathfrak{g}$-模。）

**(b)** 若在李代数$\mathfrak{g}$中，理想$\mathfrak{b}$包含于$\mathcal{C}_{i+1}\mathfrak{g}$但不包含于$\mathcal{C}_i\mathfrak{g}$，证明理想$\mathfrak{b} \cap \mathcal{C}_k\mathfrak{g}$在$0 \leqslant k \leqslant i + 1$所给范围内两两不同。（应用 (a)。）

## 解答

**(a)** 以 $\mathfrak b$ 为起点递归取与 $\mathfrak g$ 的括号，所得空间全在 $\mathfrak b$ 中，且最终为零。最后一个非零空间与全体 $\mathfrak g$ 交换，故包含在 $\mathfrak z\cap\mathfrak b$ 中。

**(b)** 若第 $k$ 层与第 $k-1$ 层相交所得相同，则对 $x\in\mathfrak b\cap\mathcal C_{k+1}\mathfrak g$，有 $[x,\mathfrak g]\subseteq\mathfrak b\cap\mathcal C_k\mathfrak g=\mathfrak b\cap\mathcal C_{k-1}\mathfrak g$，故 $x\in\mathcal C_k\mathfrak g$。所以一旦相邻两层相同，其后的相邻层也相同。假设最后两层不同，便推出整个指定范围内每步严格增加。

---
