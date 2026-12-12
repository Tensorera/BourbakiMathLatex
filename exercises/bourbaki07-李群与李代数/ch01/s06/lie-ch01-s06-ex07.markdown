## 题面

**第 7 题**

第 6 节的约定除非另有说明均有效。

**(a)** 设 g 为李代数，b 为 g 的半单理想，a 为 b 在 g 中的中心化子，于是 g 与 $b \times a$ 恒同。证明对 g 的每个理想 $\ell$，有 $\ell = (\ell \cap \mathfrak{b}) \times (\ell \cap \mathfrak{a})$。（设 $\ell_{1}$ 为 $\ell$ 到 b 上的典范投影；它是 b 的理想，因而 $\mathcal{D}\ell_{1} = \ell_{1}$；由此推出 $\ell_{1} \subset \ell$。）

**(b)** 设 $\beta$ 为 $\mathfrak{g}$ 上的不变双线性形式。证明 $\mathfrak{b}$ 与 $\mathfrak{a}$ 关于 $\beta$ 正交（利用 $\mathfrak{b} = \mathcal{D}\mathfrak{b}$ 以及 $\beta = \beta_{1} + \beta_{2}$ 这一事实，其中 $\beta_{1}$（相应地 $\beta_{2}$ ）是到 $\mathfrak{a}$（相应地 $\mathfrak{b}$ ）上的限制为零的不变双线性形式。

**(c)** 由 (a) 推出 $\mathfrak{g}$ 中存在一个最大半单理想。（考虑 $\mathfrak{g}$ 的一个极大半单理想。）

## 解答

**(a)** 设 $P$ 为 $\mathfrak l$ 在 $\mathfrak b$ 上的投影。它是半单理想，故 $P=[P,P]$。若 $x,y\in P$，可取 $x+a\in\mathfrak l$（$a\in\mathfrak a$），于是 $[x,y]=[x+a,y]\in\mathfrak l\cap\mathfrak b$。所以 $P=\mathfrak l\cap\mathfrak b$。从 $\mathfrak l$ 的每个元素减去其 $\mathfrak b$ 投影，得相应的 $\mathfrak a$ 分量也在 $\mathfrak l$ 中。

**(b)** 由不变性，$\beta([x,y],a)=\beta(x,[y,a])=0$ 对 $x,y\in\mathfrak b,\ a\in\mathfrak a$ 成立。利用 $\mathfrak b=[\mathfrak b,\mathfrak b]$ 得 $\beta(\mathfrak b,\mathfrak a)=0$，交换双线性型的两变量再作同样计算也得 $\beta(\mathfrak a,\mathfrak b)=0$。因此双线性型是两个因子的限制的直和。

**(c)** 选极大半单理想 $\mathfrak b$。任一半单理想 $\mathfrak l$ 由（a）分解，其 $\mathfrak a$ 分量是半单理想，与 $\mathfrak b$ 的直积仍是半单理想。由极大性该分量为零，故每个半单理想包含于 $\mathfrak b$。

---
