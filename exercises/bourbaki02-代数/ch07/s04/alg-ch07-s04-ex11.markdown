## 题面

设 A 为主理想整环，H 是 $E = A^{n}$ 的一个子模，$H^{0}$ 是 E 的对偶 $E^{*}$ 中与 H 正交的子模（习题 7）。设 M 是 E 的一个秩为 p 的子模，并设 $A\alpha_{i}$ ( $1 \leqslant i \leqslant p$ ) 为 M 关于 E 的不变因子，按递减顺序排列。设 $(\nu_{\mathrm{H}})$ 为 A 的诸理想 $f(\mathbf{M})$ 的最大公因子，这里 f 遍历 $H^{0}$ ；证明，对 $1 \leqslant k \leqslant p$ ，元素 $\alpha_{k}$ 是 E 的秩为 k - 1 且在 E 中有补的所有子模 H 所对应的 $\nu_{H}$ 的一个最大公因子（首先考虑 k = 1 的情形；把结果应用于 E/H 的子模 $(\mathbf{M} + \mathbf{H})/\mathbf{H}$ ，并对 E/M 的商模 $E/(M + H)$ 利用习题 8，d））。

## 解答

最后的“最大公因子”须改为**最小公倍数**。例如 $E=\mathbf Z^2$，$M=\mathbf Z(2,0)\oplus\mathbf Z(0,4)$，$k=2$。取 $H=\mathbf Z(0,1)$ 给出 $\nu_H=2$，故共同最大公因子不可能是 $\alpha_2=4$。

选适配基使 $M$ 由 $\alpha_i e_i$（$i\le p$）生成且 $\alpha_i\mid\alpha_{i+1}$。$\nu_H$ 生成投影后 $M$ 在自由商 $E/H$ 中的坐标理想。固定 $\pi$。因 $H$ 是秩 $k-1$ 的直因子，$e_1,\ldots,e_k$ 的像不能全落在模 $\pi$ 的 $H$ 中。故至少存在一个 $i\le k$，使 $e_i$ 在 $E/H$ 中某坐标不被 $\pi$ 整除，于是 $v_\pi(\nu_H)\le v_\pi(\alpha_i)\le v_\pi(\alpha_k)$。逐素数比较得 $\nu_H\mid\alpha_k$。若 $H$ 由前 $k-1$ 个基向量生成，则 $\nu_H=\alpha_k$（相伴意义下），所以最小公倍数为 $\alpha_k$。

---
