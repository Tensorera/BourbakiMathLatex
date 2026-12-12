## 题面

**第 2 题**

令 G 为 $G$$\mathbf{SL}(2, \mathbf{R})$ 的万有覆盖, $\pi$ 为从 G 到 $G$$\mathbf{SL}(2, \mathbf{R})$ 的典范态射, N 为其核.$N$

**(a)** 仿照练习 1, 证明存在从实解析流形 $\mathbf{U} \times \mathbf{R}^2$ 到实解析流形 $\mathbf{SL}(2, \mathbf{R})$ 的同构. 推出 N 同构于 $N$$\mathbf{Z}$.

**(b)** 若 $\rho$ 是 G 在复向量空间上的解析线性表示, 则 $G$$\operatorname{Ker} \rho \supset N$. ( 的表示 $\mathrm{L}(\rho)$ 通过复化定义出 $\mathfrak{sl}(2, \mathbf{R})$$\mathfrak{sl}(2, \mathbf{C})$ 的一个表示, 后者根据练习 1 具有 $\mathrm{L}(\sigma)$ 的形式, 其中 $\sigma$ 是 $\mathbf{SL}(2, \mathbf{C})$ 的一个解析线性表示. 然后 $\mathrm{L}(\sigma \circ \pi) = \mathrm{L}(\rho)$, 因而 $\sigma \circ \pi = \rho$.)

## 解答

**(a)** 对实矩阵作同一首列归一化。若单位首列为 $(v_1,v_2)^t$，第二列取 $(-v_2,v_1)^t$，得到唯一的 $u\in\mathrm{SO}(2)\simeq\mathbf U$；余下矩阵为 $\begin{pmatrix}a&b\\0&a^{-1}\end{pmatrix}$，$a>0,b\in\mathbb R$，由 $(\log a,b)$ 参数化为 $\mathbb R^2$。正、逆映射实解析。故 $\pi_1(\mathrm{SL}(2,\mathbb R))\simeq\pi_1(\mathbf U)\simeq\mathbb Z$，它就是万有覆叠同态的核 $N$。

**(b)** $L(\rho)$ 是 $\mathfrak{sl}_2(\mathbb R)$ 在复空间上的实李表示，复线性延拓为 $\mathfrak{sl}_2(\mathbb C)$ 的复李表示。由上题的单连通性与李代数同态的积分定理，它积分为 $\mathrm{SL}(2,\mathbb C)$ 的解析线性表示 $\sigma$。将 $\sigma$ 限制到 $\mathrm{SL}(2,\mathbb R)$ 再与 $\pi$ 复合，得到与 $\rho$ 相同的微分。两同态在共同指数邻域相同，且 $G$ 连通，由该邻域生成，故 $\rho=\sigma\circ\pi$（复合中使用实群的典范包含）。所以 $N\subset\ker\rho$。

---
