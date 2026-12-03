## 题面

设 $\mathbf{F}$ 是域 $\mathbf{K}$ —— 特征为 $p > 0$ —— 的一个可分扩张。证明：若 $\mathbf{E}$ 是 $\mathbf{F}$ 的一个在 $\mathbf{K}$ 上相对完全的子扩张（V，第 170 页，习题 1），则 $\mathbf{F}$ 在 $\mathbf{E}$ 上可分。

## 解答

可分性给出嵌入 $K\otimes_{K^p}F^p\hookrightarrow F$，由相对完全性有 $E=K(E^p)$。因 $K/K^p$ 是代数扩张，$K\otimes_{K^p}E^p$ 也注入 $F$ 且为域，故自然等于 $K(E^p)=E$。由此
$$
E\otimes_{E^p}F^p\simeq K\otimes_{K^p}F^p\hookrightarrow F.
$$
也就是 $E$ 与 $F^p$ 在 $E^p$ 上线性不相交，恰为 $F/E$ 的可分性。

---
