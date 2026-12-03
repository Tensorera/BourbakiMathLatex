## 题面

设 E、F 为两个向量空间，u、v 为从 E 到 F 的两个线性映射。

(a) 证明以下不等式成立：

$$
\begin{array}{c} \operatorname{rg} (v) \leqslant \operatorname{rg} (u + v) + \operatorname{rg} (u) \\ \operatorname{rg} (u + v) \leqslant \inf (\dim (\mathrm{E}), \dim (\mathrm{F}), \operatorname{rg} (u) + \operatorname{rg} (v)). \end{array}
$$

若E和F是有限维的，证明 $\operatorname{rg}(u + v)$ 可以取满足不等式的任意整数值

$$
\left| \operatorname{rg} (u) - \operatorname{rg} (v) \right| \leqslant \operatorname{rg} (u + v) \leqslant \inf (\dim (\mathrm{E}), \dim (\mathrm{F}), \operatorname{rg} (u) + \operatorname{rg} (v)).
$$

(b) 证明

$$
\dim (\operatorname{Ker} (u + v)) \leqslant \dim (\operatorname{Ker} (u) \cap \operatorname{Ker} (v)) + \dim (\operatorname{Im} (u) \cap \operatorname{Im} (v)).
$$

(c) 证明

$$
\dim (\operatorname{Coker} (u + v)) \leqslant \dim (\operatorname{Coker} (u)) + \operatorname{rg} (v).
$$

（若 $\mathbf{V}$ 是 $\operatorname{Ker}(v)$ 在 $\mathbf{E}$ 中的一个补子空间，注意

$$
u (\operatorname{Ker} (v)) \subset \operatorname{Im} (u + v) \quad \text { and } \quad \dim (u (\mathbf {V})) \leqslant \operatorname{rg} (v).)
$$

## 解答

**(a)** 由 $\operatorname{Im}(u+v)\subseteq\operatorname{Im}u+\operatorname{Im}v$，秩至多为两秩之和，并且至多为 $\dim E$、$\dim F$。再用 $v=(u+v)-u$ 得第一个不等式。有限维时也可交换 $u,v$，得绝对值下界。

整数范围的可达性有一个题面未列的例外：若 $E,F$ 都是 $\mathbf F_2$ 上的一维空间，两秩均为 $1$，则两个映射相同，和只能是零，不能达到整数 $1$。下面证明除此之外所列范围都可达。设两秩 $r\ge s$，目标秩为 $t$，且 $p=\min(\dim E,\dim F)$。可在两个空间选取 $p$ 个对应坐标，以下构造均在这些坐标进行，除明确说明外其余坐标取零。

若 $|K|>2$，取 $r$ 个对角位置给 $u$，$s$ 个给 $v$，其并有 $q=\max(r,t)$ 个，交有 $r+s-q$ 个（由题设范围，此安排可行）。$u$ 的非零系数取 $1$。在公共位置上，令 $v$ 的系数为 $-1$ 会相消，取另一非零系数则不相消。在独占位置上令非零系数为 $1$。可恰选 $q-t$ 个公共位置相消，因为 $q-t\le r+s-q$（$q=t$ 时显然，$q=r$ 时由 $t\ge r-s$）。所得秩为 $t$。

若 $K=\mathbf F_2$，先设 $t\le r$ 且 $s\ge2$。在独占的 $r-s$ 个坐标上取 $u=1,v=0$。在公共的 $s$ 个坐标上取 $u=1$、$v$ 为一个可逆算子，使 $1+v$ 的秩为 $k=t-(r-s)$。$k=0$ 时取 $v=1$；$k=1$ 时取 $v=1+N$，其中 $N$ 是平方为零的秩一映射。$k\ge2$ 时，由习题 9(c)，在 $k$ 维块取 $v$ 与 $1+v$ 都可逆，在余下的块取 $v=1$。若 $s=0$，零映射即可。若 $s=1$ 且 $t\le r$，$t=r-1$ 可通过一个公共坐标相消得到；$t=r$ 且 $r\ge2$ 时，在 $r$ 维块取 $u=1$、$v=N$ 为秩一平方零映射。$t=r=s=1$ 时，只要定义域或值域有两维，就取两个秩一映射同像而来自两个独立形式，或同一形式而像向量独立。它们的和仍秩一；余下就是前述例外。

最后在 $K=\mathbf F_2,t>r$ 时，取对角支集的并维数为 $t$。设公共块维数 $k=r+s-t$。$k=0$ 时各取恒等即可。$k\ge2$ 时，在公共块取 $u=1$，$v$ 与 $1+v$ 可逆，其余独占块照旧。若 $k=1$，把这一公共坐标和一个独占坐标合成二维块。在拥有独占坐标的一方取恒等，另一方取秩一平方零映射。两秩仍是原来所需的 $2,1$，且其和可逆。这使所有 $t$ 个坐标都贡献秩。

**(b)** 限制 $u$ 到 $\ker(u+v)$，其像包含于 $\operatorname{Im}u\cap\operatorname{Im}v$，因为在此 $ux=-vx$。限制的核是 $\ker u\cap\ker v$。用核及像的维数公式，即得不等式。

**(c)** 取 $V$ 为 $\ker v$ 的补空间。$\operatorname{Im}u$ 包含于 $\operatorname{Im}(u+v)+u(V)$，因为在 $\ker v$ 上 $u=u+v$。再取 $\operatorname{Im}u$ 的补空间 $W$ 于 $F$。于是 $F/\operatorname{Im}(u+v)$ 由 $W$ 与 $u(V)$ 的像生成，其维数至多 $\dim W+\dim u(V)\le\dim\operatorname{coker}u+\operatorname{rg}v$。

---
