## 题面

**第 16 题** ¶

(a) 设 A 为 Prüfer 整环，M 为 A 的分式域 K 上有限秩 n 向量空间 V 中的有限生成格。证明存在 V 的基 $(e_{i})_{1 \leqslant i \leqslant n}$ 与 n 个分式理想 $a_{i}$（$1 \leqslant i \leqslant n$），使 M 等于诸 $a_{i}e_{i}$ 的直和。（对 n 作归纳论证：若 $(u_{i})_{1\leq i\leq n}$ 是 V 的一组基，考虑有限生成分式理想 $b_{1}$（由 M 中元素的 $u_{1}$ -坐标生成）；通过考虑 A-模 $b_{1}^{-1}M$，归结为 $b_{1}=A$ 的情形。）

由此推出，若 W 是 V 的子空间，则 M ∩ W 是 M 的直和项。

**(b)** 设 M 是 $A^{n}$ 的子模，等于诸 $a_{i}e_{i}$ 的直和，其中诸 $a_{i}$ 是 A 的有限生成（整）理想，且 $(e_{i})_{1\leqslant i\leqslant n}$ 是 $A^{n}$ 的典范基。证明存在基 $(u_{i})_{1\leqslant i\leqslant n}$（在 $A^{n}$ 中）与 A 的理想 $b_{i}$，使 M 是诸 $b_{i}u_{i}$ 的直和，且 $b_{i}$ 整除 $b_{i+1}$（对 $1\leqslant i\leqslant n-1$）。（归结为 n=2 且 $a_{1}+a_{2}=A$ 的情形。）

## 解答

**(a)** 用任意非零 $K$-线性坐标泛函 $V\to K$。$M$ 的像是非零有限生成分式理想 $\mathfrak a$，在 Prüfer 环中可逆，因而投射。于是 $0\to M_0\to M\to\mathfrak a\to0$ 分裂，$M_0$ 是有限生成格，其秩少一。分裂映射扩张到 $K$ 后，以向量 $e$ 表示，使对应因子为 $\mathfrak a e$。对 $M_0$ 归纳即得。对任意 $W\subseteq V$，$M/(M\cap W)$ 嵌入 $V/W$，是有限生成无挠模，故也是投射模（在其生成的向量空间上应用刚才结论）。所以 $M\cap W$ 是直和因子。

**(b)** 先设两个理想 $\mathfrak a+\mathfrak b=A$。取 $\alpha\in\mathfrak a,\beta\in\mathfrak b$ 且 $\alpha+\beta=1$。新基 $u=(\alpha,\beta),v=(-1,1)$ 的行列式为 $1$。对 $(x,y)\in\mathfrak a\oplus\mathfrak b$，$v$ 坐标是 $\alpha y-\beta x\in\mathfrak a\mathfrak b$，且 $Au$ 与 $\mathfrak a\mathfrak b v$ 都在原模中。故得到 $Au\oplus\mathfrak a\mathfrak b v$。

对任意两个不同时为零的理想，先除以可逆理想 $\mathfrak c=\mathfrak a+\mathfrak b$，应用上一步再乘回。得到新系数理想 $\mathfrak c$ 与 $\mathfrak a\mathfrak b/\mathfrak c=\mathfrak a\cap\mathfrak b$（最后等式可在每个赋值局部环检查）。同时为零时不动。对每相邻的一对作这种替换，按有限次相邻交换排序的顺序扫描，便得到依包含递降的列：在每个极大理想处，各理想全序可比，替换正是把较大的移到左边，有限次扫描排序。这些局部包含推出全局包含，每次替换都是相应两个基向量的可逆变换，故得到所求基。

---
