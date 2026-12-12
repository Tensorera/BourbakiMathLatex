## 题面

**a)** 设 X 、Y 是两个局部紧空间，K ⊂ X 、L ⊂ Y 是两个紧集，A 是空间 $\mathcal{K}(X \times Y, K \times L; \mathbf{C})$ 的一个紧子集。对每个整数 $n$ ，设 $V_n$ 是 K 的一致结构的一个近域，使得对每对 $(x', x'') \in V_n$ 、每个 $y \in L$ 及每个函数 $f \in A$ ，

$$
\left| f (x ^ {\prime}, y) - f (x ^ {\prime \prime}, y) \right| \leqslant 1 / n ^ {2}.
$$

设 $C_n$ 是函数 $y \mapsto n(f(x', y) - f(x'', y))$ （对所有对 $(x', x'') \in V_n$ 及每个 $f \in A$ ）所成的集；试证：并 $C$ ，即诸 $C_n$ （对所有 $n \geqslant 1$ ）的并，是 $\mathcal{K}(Y, L; \mathbf{C})$ 的相对紧子集。

**b)** 设 B 是 C 与映射 $y \mapsto f(x, y)$ （对 $x \in K$ 及 $f \in A$ ）所成之集的并，它是 $\mathcal{K}(\mathrm{Y}, \mathrm{L}; \mathbf{C})$ 的一个相对紧子集。试证：当 $\nu$ 遍历极 $B^{\circ}$ （B 在 $\mathcal{M}(\mathrm{Y}; \mathbf{C})$ 中的）且 f 遍历 A 时，映射所成之集

$$
y \mapsto \int f (x, y) d \nu (y)
$$

在 $\mathcal{H}(\mathrm{X},\mathrm{K};\mathbf{C})$ 中相对紧

**c)** 由 b) 推出：映射 $(\mu, \nu) \mapsto \mu \otimes \nu$ （从 $\mathcal{M}(\mathrm{X}; \mathbf{C}) \times \mathcal{M}(\mathrm{Y}; \mathbf{C})$ 到 $\mathcal{M}(\mathrm{X} \times \mathrm{Y}; \mathbf{C})$ 中）当 $\mathcal{M}(\mathrm{X}; \mathbf{C})$ 、$\mathcal{M}(\mathrm{Y}; \mathbf{C})$ 及 $\mathcal{M}(\mathrm{X} \times \mathrm{Y}; \mathbf{C})$ 均赋以严格紧收敛拓扑时是连续的。

## 解答

**(a)** 映射 $(f,x',x'')\mapsto f(x',\cdot)-f(x'',\cdot)$ 在紧的 $A\times K\times K$ 上连续到一致范数空间：先用 $f$ 的一致误差，再用每个固定 $f$ 在紧矩形上的一致连续性。因此每个定 $n$ 的 $C_n$ 相对紧。且其元素范数都 $\le1/n$，所以所有 $C_n$ 的并全有界，即给任意精度从有限多个低 $n$ 取有限网，再用零覆盖其余。完备性使它相对紧。

**(b)** 不带差的截面族是 $A\times K$ 的连续像，故紧；结合 (a)，$B$ 相对紧。记 $h_{\nu,f}(x)=\int f(x,y)\,d\nu(y)$（题式的自由变量为 $x$）。因 $\nu\in B^\circ$，所有这些 $h$ 一致满足 $|h(x)|\le1$，且 $(x',x'')\in V_n$ 时 $|h(x')-h(x'')|\le1/n$。它们支撑于 $K$ 并在边界为零，所以是该阶段内的一致有界等度连续族。Ascoli 定理给相对紧。

**(c)** 给严格紧的测试集 $A$，取共同紧矩形支集 $K\times L$。令 $H$ 为 (b) 的函数族的紧闭包，则 $\nu\in B^\circ$ 且 $\mu\in H^\circ$ 时，对 $f\in A$ 有 $|(\mu\otimes\nu)(f)|=|\mu(h_{\nu,f})|\le1$。因 $\overline B,H$ 俱严格紧，两极集均为各自的零邻域。将任一极集再缩放即可达到任意精度，给在零点的联合连续性。极集邻域吸收每个固定量，从而也给分别连续；展开差，即为处处联合连续。

---
