## 题面

(a) 直接证明（不使用同构 $\phi_p$ ）：每个 $(n - 1)$ -向量（在 $n$ 维向量空间上的）都是纯的。

(b) 设 A 是域 K 上的一个交换代数，其基由单位元 1 和三个元素 $a_{1}$ , $a_{2}$ , $a_{3}$ 组成，它们彼此之间的乘积为零。设 E 为 A-模 $\mathbf{A}^3$ ，而 $(e_i)_{1\leqslant i\leqslant 3}$ 为其典范基；证明双向量

$$
a _ {1} (e _ {2} \land e _ {3}) + a _ {2} (e _ {3} \land e _ {1}) + a _ {3} (e _ {1} \land e _ {2})
$$

不是纯的。

## 解答

**(a)** 设 $n\ge2$，取基 $e_1,\ldots,e_n$。若 $z\ne0$，通过调整基顺序可设 $e_1\wedge\cdots\wedge e_{n-1}$ 的系数为 $a\ne0$。考虑
$$
a(e_1+t_1e_n)\wedge\cdots\wedge(e_{n-1}+t_{n-1}e_n).
$$
展开时，含两个以上 $e_n$ 的项都消失。其余各项恰是原来的 $n-1$ 次基外积：一个不含 $e_n$，其余分别以 $e_n$ 取代一个 $e_i$，相应系数为 $\pm a t_i$。由于 $a\ne0$，可逐一选 $t_i$ 使所有系数与 $z$ 一致。故 $z$ 纯，零向量也可分解为含一个零因子的外积。$n=1$ 时 $\bigwedge^0 E=K$，按零次外幂的标量约定结论成立。

**(b)** 写 $\mathfrak m=Ka_1+Ka_2+Ka_3$，则 $\mathfrak m^2=0$。假设题中向量等于 $u\wedge v$，把 $u,v$ 模 $\mathfrak m$ 化到 $K^3$ 中，得到 $u_0\wedge v_0=0$，故两者线性相关。若两者都为零，则 $u,v$ 的全部坐标均在 $\mathfrak m$，乘积为零，矛盾。交换 $u,v$ 并改号（若必要）可设 $u_0\ne0$。从 $v$ 减去 $u$ 的一个 $K$ 倍数使 $v_0=0$，而外积保持不变。于是 $v=\sum_i a_i v_i$，其中 $v_i\in K^3$。因 $\mathfrak m^2=0$，有 $u\wedge v=\sum_i a_i(u_0\wedge v_i)$。由三个 $a_i$ 的线性无关性，$u_0\wedge v_1,u_0\wedge v_2,u_0\wedge v_3$ 分别等于题给的三个坐标双向量（允许统一改号）。把 $u_0$ 再乘入，得它同时属于三个坐标平面 $\operatorname{span}(e_2,e_3)$、$\operatorname{span}(e_3,e_1)$、$\operatorname{span}(e_1,e_2)$。三者交为零，矛盾。故题给双向量不纯。

---
