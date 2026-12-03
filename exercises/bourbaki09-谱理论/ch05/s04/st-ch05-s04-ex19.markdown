## 题面

设 G 为赋有规范化哈尔测度 $\mu$ 的紧群，$f \in \mathcal{C}(\mathrm{G})$ 为 G 上的连续函数。存在不可约表示 $\pi \in \widehat{G}$ ，使得 $f = \dim(\pi)^{-1}\chi_{\pi}$ ，当且仅当

$$
\int_ {\mathrm{G}} f (x g x ^ {- 1} h) d \mu (x) = f (g) f (h)
$$

对所有 $(g,h)\in \mathrm{G}^2$ 成立

## 解答

原等式还有零函数解，故表述须加上 $f\ne0$（等价于再要求 $f(e)=1$）。

若 $f=\chi_\pi/\dim\pi$，则 $\int_G\pi(xgx^{-1})\,dx$ 与 $\pi(G)$ 交换，因而按 Schur 引理等于 $f(g)I$（取迹确定标量）。与 $\pi(h)$ 相乘取归一化迹即得式子。

反过来，假设 $f\ne0$ 且满足所给等式。令 $g=e$ 先得 $f(e)=1$。再令 $h=e$，得到 $f$ 等于其沿共轭取平均，故是中心函数。紧群的不可约字符在中心 $L^2$ 空间中完备，所以存在 $\pi$ 使 $c_\pi=\int f(h)\overline{\chi_\pi(h)}\,dh\ne0$。将题式乘 $\overline{\chi_\pi(h)}$ 对 $h$ 积分。左端作变量替换 $y=xgx^{-1}h$ 后，$\overline{\chi_\pi(h)}=\operatorname{tr}(\pi(y^{-1})\pi(xgx^{-1}))$，再用上述 Schur 平均，得左端为 $c_\pi\,\chi_\pi(g)/\dim\pi$。右端为 $f(g)c_\pi$。消去非零系数即得所求。

---
