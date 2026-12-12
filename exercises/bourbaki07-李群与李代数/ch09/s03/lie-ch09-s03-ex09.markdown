## 题面

**第 9 题**

设 g 是紧李代数，t 是 g 的一个嘉当子代数；设 $(\mathrm{X}_{\alpha})_{\alpha\in\mathbb{R}}$ 是分裂约化代数 $(\mathfrak{g}_{\mathbf{C}},\mathfrak{t}_{\mathbf{C}})$ 中的一个谢瓦莱系，使得 $X_{\alpha}$ 与 $X_{-\alpha}$（关于 g）对所有 $\alpha\in R$ 共轭。

**a)** 设 $\mathcal{T}$ 是一个 $\mathbf{Z}$-子模，包含于 $\mathfrak{t}_{\mathbf{C}}$，它包含诸 $iH_{\alpha}$（$\alpha \in \mathrm{R}$），且满足 $\alpha(\mathcal{T}) \subset \mathbf{Z}i$（对所有 $\alpha \in \mathrm{R}$）。证明 $\mathbf{Z}$-子模 $\mathcal{G}$（$\mathfrak{g}_{\mathbf{C}}$ 中由 $\mathcal{T}$ 和诸元素 $u_{\alpha}$、$v_{\alpha}$（$\alpha \in \mathrm{R}$）生成的）是一个 $\mathbf{Z}$-李子代数（在 $\mathfrak{g}$ 中）。

**b)** 设 g（相应地 t）是紧群 G（相应地 G 的一个极大环面 T）的李代数。设 $\Gamma(\mathrm{T})$ 是同态 $\exp_{\mathrm{T}}:t\to\mathrm{T}$ 的核。证明 Z-模 $(2\pi)^{-1}\varGamma(\mathrm{T})$ 满足 a) 的假设。

**c)** 设 $\langle,\rangle$ 是 g 上的一个不变内积；设 $\mu$（相应地 $\tau$） 是当 g（相应地 t）借助一个标准正交基与空间 $R^{n}$ 等同时，对应于 Lebesgue 测度的 g（相应地 t）上的 Haar 测度。再用 $\mu$（相应地 $\tau$） 表示 g/G（相应地 t/T）上由 $\mu$（相应地 $\tau$） 除以 G（相应地 T）上的规范化 Haar 测度所得的商测度。证明公式 $\mu(\mathfrak{g}/\mathcal{G})=\tau(\mathfrak{t}/\mathcal{T}).\prod_{\alpha\in\mathrm{R}_{+}}\langle iH_{\alpha},iH_{\alpha}\rangle$。

## 解答

a) 设 \(u_\alpha=X_\alpha+X_{-\alpha},\ v_\alpha=i(X_\alpha-X_{-\alpha})\)，则它们在实型 \(\mathfrak g\) 中。要保证题求 \(\mathcal G\subset\mathfrak g\)，还须 \(\mathcal T\subset\mathfrak t\)。原条件对中心不起限制，例如一维交换 \(\mathfrak g=\mathbb R\) 可取 \(\mathcal T=\mathbb Z i\subset\mathbb C\)，根为空而 \(\mathcal T\not\subset\mathfrak g\)。对于半单部分根分离 Cartan 元，条件 \(\alpha(\mathcal T)\subset i\mathbb Z\) 已保证其投影在正确实型。加入 \(\mathcal T\subset\mathfrak t\) 后，no. 2 的括号公式给
\[
[h,u_\alpha]=-i\alpha(h)v_\alpha,\quad
[h,v_\alpha]=i\alpha(h)u_\alpha,\quad
[u_\alpha,v_\alpha]=2iH_\alpha .
\]
不同根对间的各括号为 \(u_{\alpha\pm\beta},v_{\alpha\pm\beta}\) 的整系数组合（不存在的根项取零），由 Chevalley 常数为整数。故生成模闭于括号，成为所求整 Lie 子代数。

b) 对 \(X\in\Gamma(T)\)，\(\operatorname{Ad}(\exp X)\) 恒等，在 \(\alpha\)-根空间即 \(e^{\alpha(X)}=1\)，故 \(\alpha(X)\in2\pi i\mathbb Z\)。又 \(iH_\alpha,u_\alpha,v_\alpha\) 生成一个紧 \(\mathfrak{su}_2\)，由单连通 \(\mathrm{SU}(2)\) 积分到 \(G\)。其中 \(iH_\alpha\) 对应 \(\operatorname{diag}(i,-i)\)，故 \(\exp(2\pi i H_\alpha)=1\)。于是 \(\mathcal T=(2\pi)^{-1}\Gamma(T)\subset\mathfrak t\) 满足 a) 的条件。

c) 以 \(\mathcal T\) 为 \(\mathfrak t\) 中的满格（如 b)），并把题中的商理解为 \(\mathfrak g/\mathcal G,\mathfrak t/\mathcal T\) 的 Lebesgue 余体积，才有题求有限体积。实 Cartan 部与各正根平面相互正交，各根平面中 \(u_\alpha,v_\alpha\) 正交（\(\operatorname{ad}(iH_\alpha)\) 在其中为旋转生成元）。同一算子满足 \([iH_\alpha,u_\alpha]=2v_\alpha\)，\([iH_\alpha,v_\alpha]=-2u_\alpha\)，所以两个向量等长。不变性再给
\[
2\|iH_\alpha\|^2=([u_\alpha,v_\alpha]|iH_\alpha)
=(u_\alpha|[v_\alpha,iH_\alpha])=2\|u_\alpha\|^2.
\]
故根平面内两整生成元张成的格的面积为 \(\|iH_\alpha\|^2\)。整模是 \(\mathcal T\) 与这些平面格的正交直和，所以余体积相乘，得到 \(\mu(\mathfrak g/\mathcal G)=\tau(\mathfrak t/\mathcal T)\prod_{\alpha>0}\|iH_\alpha\|^2\)。原 a) 对任意子模并未保证满格，例如中心可有稠密子模，故不能在没有余体积假设时解释成等式。

---
