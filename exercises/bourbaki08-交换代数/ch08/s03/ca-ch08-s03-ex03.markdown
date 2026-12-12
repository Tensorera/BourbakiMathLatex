## 题面

**第 3 题**

**a)** 令 A 为诺特局部环，令 p 为 A 的素理想。证明不等式 $\dim_{\mathfrak{p}}(\mathbf{A}) \geqslant \mathrm{ht}(\mathfrak{p}) + \dim(\mathbf{A}/\mathfrak{p}) - 1$。

**b)** 证明存在维数为 3 的诺特局部环 R，具有素理想 q，使得 ht(q) = 1 且 dim(R/q) = 1。（使用习题 16，第~83页，取 $\mathbf{R} = \mathbf{A}[\mathbf{U}]_{\mathbf{q}}$，并令 q = pR。）令 $f \in \mathfrak{m}_{\mathbb{R}} - \mathfrak{q}$；证明 $\dim(\mathbf{R}_{f}) = 2$（使用习题 1，第~86页）；因此有 $\dim_{\mathfrak{q}}(\mathbf{R}) = 2$，而 $\operatorname{ht}(\mathfrak{q}) + \dim(\mathbf{R}/\mathfrak{q}) - 1 = 1.$

## 解答

**a)** 这里 $\dim_{\mathfrak p}(A)$ 是包含 $\mathfrak p$ 的开邻域的维数下确界。对任意 $f\notin\mathfrak p$，$\mathfrak p$ 下的整个素链都在 $D(f)$ 中。若 $\mathfrak p$ 不是极大理想，在 $D=A/\mathfrak p$ 中的对应开集包含泛点。若 $f$ 的像不是单位，习题 1(d) 给长度 $\dim(A/\mathfrak p)-1$ 的链；若是单位，整条谱的维数更大。将上部链从 $\mathfrak p$ 起接到下部的最长链，得所给下界。若 $\mathfrak p=\mathfrak m$，每个邻域都是全谱，显然也满足下界。按所有主开邻域取下确界即证。

**b)** 依 VIII §1 习题 15–16 的半局部黏合构造，取其二维局部整环 $A$，及 $S=A[U]$ 中的素理想 $p\subsetneq q_1$，其中 $\operatorname{ht}(p)=1$、$\operatorname{ht}(q_1)=3$ 且中间无素。令 $R=S_{q_1}$、$\mathfrak q=pR$。于是 $\dim R=3$、$\operatorname{ht}\mathfrak q=1$，并由饱和性 $\dim R/\mathfrak q=1$。对任意 $f\in\mathfrak m_R\setminus\mathfrak q$，$R$ 是整环且 $D(f)$ 是包含泛点的真开集，习题 1(d) 给 $\dim R_f=2$。其他主开邻域若由单位给出，则维数为三，因此下确界正是二。此时 a) 的右端为 $1+1-1=1$，可严格小于左端。

---
