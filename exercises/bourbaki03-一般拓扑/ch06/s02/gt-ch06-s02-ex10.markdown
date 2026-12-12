## 题面

设 $H_{n,p,q}$ 表示 $R^{n}$ 中由方程

$$
x _ {1} ^ {2} + x _ {2} ^ {2} + \dots + x _ {p} ^ {2} - x _ {p + 1} ^ {2} - \dots - x _ {p + q} ^ {2} = \mathrm{I} \quad (p + q \leqslant n).
$$

所定义的“二次超曲面”。证明 $\mathbf{H}_{n,p,q}$ 同胚于 $\mathbf{S}_{p - 1}\times \mathbf{R}^{n - p}$ 。

## 解答

写坐标为 $(u,v,w)\in\mathbf R^p\times\mathbf R^q\times\mathbf R^{n-p-q}$。条件是 $\|u\|^2=1+\|v\|^2$。于是
\[
(s,v,w)\longmapsto(\sqrt{1+\|v\|^2}\,s,v,w)
\]
是从 $\mathbf S_{p-1}\times\mathbf R^{n-p}$ 到所求曲面的连续双射，逆由将第一块除以其范数给出，故为同胚。通常题意有 $p\ge1$；若允许 $p=0$，方程无解。

---
