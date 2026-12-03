## 题面

用第 6 节定理 8 的记号，设 $u$ 表示线性映射 $x \mapsto (\langle x, x_i^* \rangle)$ （由 $\mathbf{E}$ 到 $\mathbf{K}_s^{\mathbf{I}}$ ），并设 $y_0 = (\eta_i)$ 。 $\mathbf{K}_d^{(\mathbf{I})}$ 与 $\mathbf{K}_s^{\mathbf{I}}$ 的对偶的一个子空间在 $\mathbf{K}_d^{(\mathbf{I})}$ 到其双对偶的典范映射下恒等；然后证明：若 $\mathbf{N}'$ 是 $^t u$ 的核，则定理 3（第 5 节）的条件表达了下述事实： $y_0$ 与 $\mathbf{N}'$ 和 $\mathbf{K}_d^{(\mathbf{I})}$ 的交正交。当 $\mathbf{I}$ 无限且方程组 (21)（第 5 节）具有有限秩时，证明这个交不同于 $\mathbf{N}'$ （注意 $\mathbf{N}'$ 这时具有有限余维数）。

## 解答

令 $D=K_d^{(I)}$，即有限支集的右向量族组成的空间。配对
$$
\langle y,a\rangle=\sum_{i\in I} y_i a_i
\qquad(y\in K_s^I,\ a\in D)
$$
把 $K_s^I$ 识别为 $D^*$：右线性形式由各坐标基元上的值决定，任一系数族都可这样出现。于是 $D$ 的典范双对偶嵌入就是把有限支集的 $a$ 识别为上述评价形式，作为 $(K_s^I)^*$ 的子空间。

记 $N'=\ker(u^{\mathrm t})$。对 $a=(a_i)\in D$，有
$$
u^{\mathrm t}(a)(x)=\sum_i\langle x,x_i^*\rangle a_i
=\left\langle x,\sum_i x_i^*a_i\right\rangle.
$$
故 $a\in N'\cap D$ 正好表示方程左侧的一项有限支集关系。解存在的题述条件正是每个这样 $a$ 都满足 $\langle y_0,a\rangle=\sum_i\eta_i a_i=0$。这个条件见第 6 号的定理 8。

若 $I$ 无限且方程组有限秩，则 $u$ 有限秩，因而 $u^{\mathrm t}$ 也有限秩（其像等同于 $(\operatorname{Im}u)^*$，由对形式在子空间上的限制与延拓可见）。因此 $N'$ 在 $(K_s^I)^*$ 中有有限余维。另一方面，$\dim D=|I|$，而习题 3(d) 给出 $\dim K_s^I=|K|^{|I|}>|I|$，且任一空间的对偶维数至少是原空间的维数（坐标形式给出此下界）。所以 $(K_s^I)^*$ 的维数严格大于 $|I|$，一个包含在 $D$ 中的子空间不可能在其中只有有限余维。因此 $N'\cap D\ne N'$。

---
