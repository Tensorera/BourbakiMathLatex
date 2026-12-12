## 题面

**第 8 题**

证明李代数 $\mathfrak{g}$ 的包络双代数有逆运算 $i$，且 $i(x) = -x$ 对所有 $x \in \sigma(\mathfrak{g})$ 成立。

## 解答

李代数映射 $x\mapsto-\sigma(x)$ 从 $\mathfrak g$ 到 $U(\mathfrak g)^{\mathrm{op}}$ 所伴的李代数保持括号，因为对合代数的交换子是原交换子的负值。包络代数的泛性质因此给出反代数同态 $i$，满足 $i(\sigma(x))=-\sigma(x)$、$i(1)=1$。

设 $c(u)=\sum u_1\otimes u_2$。对 $u=1$ 或本原生成元，两式 $\sum i(u_1)u_2=\sum u_1 i(u_2)=\varepsilon(u)1$ 直接成立。若对 $u,v$ 均成立，由 $c(uv)=\sum u_1 v_1\otimes u_2 v_2$ 及反乘性，
$$
\sum i(u_1v_1)u_2v_2=\sum i(v_1)\bigl(\sum i(u_1)u_2\bigr)v_2=\varepsilon(u)\varepsilon(v)1 .
$$
另一式同样先将 $v_1i(v_2)$ 求和。由生成性与线性性，两式对全部 $U$ 成立，故 $i$ 是余乘法所定义的卷积逆运算。

---
