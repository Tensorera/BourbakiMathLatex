## 题面

设 H 是群 G 中指数有限的一个子群。假设 G 是 H 的诸共轭子群之并。证明 H = G。（利用习题 5 把它归结为 G 为有限群的情形。在后一情形，注意：

$$
\operatorname{Card} \left(\bigcup_ {x \in G} x H x ^ {- 1}\right) \leqslant 1 + (\operatorname{Card} (H) - 1) \operatorname{Card} (G / H).)
$$

## 解答

令 $N=\bigcap_{g\in G}gHg^{-1}$。由第 5 题，$G/N$ 有限。若 $G$ 是 $H$ 的共轭子群之并，则 $G/N$ 也是 $H/N$ 的共轭子群之并。如果在有限群中证明结论，就可推出 $H/N=G/N$，进而有 $H=G$。

现在设 $G$ 有限，且令 $n=[G:H]$。共轭子群数为 $[G:N_G(H)]\leqslant n$，每个共轭子群有 $|H|$ 个元素，并且都包含 $e$。其并集至多有 $1+n(|H|-1)=|G|-(n-1)$ 个元素。若并集为 $G$，便有 $n\leqslant1$，所以 $H=G$。

---
