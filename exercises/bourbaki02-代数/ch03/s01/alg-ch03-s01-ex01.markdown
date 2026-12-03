## 题面

设 E 是（交换）域 K 上的一个代数，且 L 是 K 的一个交换扩域。证明：若代数 $\mathrm{E}_{(L)}$ 具有单位元，则 E 亦然（参见 II，§ 3，第 5 号，命题 6）。

## 解答

设 $u=\sum_i x_i\otimes\lambda_i$ 是 $E_{(L)}$ 的单位元。取 $K$-线性映射 $\ell:L\to K$ 使 $\ell(1)=1$，例如将 $1$ 扩充为基，再取对应坐标。置 $e=\sum_i\ell(\lambda_i)x_i$。对任意 $x\in E$，分别将 $\mathrm{id}_E\otimes\ell$ 用于 $u(x\otimes1)=x\otimes1$ 和 $(x\otimes1)u=x\otimes1$，得到 $ex=xe=x$。故 $e$ 是 $E$ 的单位元。

---
