## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

对每个非零实数 t，我们记 $s(t) = t/|t|$，并置 $s(0) = 0$（符号函数）。

若 E 是一个拓扑向量空间，$(x_{h})_{h\in\mathbf{Z}}$ 是 E 的元素的一个族，我们称通项为 $x_{h}$ 的级数在 E 中对称收敛到 $x\in E$，如果序列 $(s_{n})_{n\geqslant1}$（由

$$
s _ {n} = \sum_ {- n \leqslant h \leqslant n} x _ {h}
$$

所定义）在 E 中收敛到 $x$。

局部紧拓扑空间 X 上的概率测度是总质量为 1 的正测度。我们用 $\mathcal{P}(\mathrm{X})$ 表示 X 上概率测度所成的集合。

除另有说明外，G 表示一个局部紧交换拓扑群。

设 $p \geqslant 3$ 是素数，$k \geqslant 1$ 是整数。我们记 $G = F_{p}^{k}$。给 G 赋以总质量为 1 的 Haar 测度，并把 $\widehat{G}$ 与 G 借助下述映射等同：该映射把 $n = (n_{1}, \ldots, n_{k}) \in G$ 映为特征标

$$
e _ {n} \colon x \mapsto \exp \left(\frac {2 i \pi}{p} \sum_ {j = 1} ^ {k} n _ {j} x _ {j}\right).
$$

对函数 $f_{1}, f_{2}, f_{3}$（从 G 到 $\mathbf{C}$），我们记

$$
\Lambda (f _ {1}, f _ {2}, f _ {3}) = \frac {1}{p ^ {2 k}} \sum_ {x \in \mathrm{G}} \sum_ {h \in \mathrm{G}} f _ {1} (x) f _ {2} (x + h) f _ {3} (x + 2 h).
$$

我们用 $\| f\|$ 表示 $f$ 在 $\mathrm{L}^2 (\mathrm{G})$ 中的范数。

**a)** 我们有

$$
\Lambda (1, f _ {2}, f _ {3}) = \left(\frac {1}{p ^ {k}} \sum_ {x \in \mathrm{G}} f _ {2} (x)\right) \left(\frac {1}{p ^ {k}} \sum_ {x \in \mathrm{G}} f _ {3} (x)\right)
$$

以及

$$
\Lambda (1, 1, f _ {3}) = \frac {1}{p ^ {k}} \sum_ {x \in \mathrm{G}} f _ {3} (x).
$$

**b)** 我们有

$$
\Lambda (f _ {1}, f _ {2}, f _ {3}) = \sum_ {t \in \mathrm{G}} \widehat {f} _ {1} (t) \widehat {f} _ {2} (- 2 t) \widehat {f} _ {3} (t),
$$

以及

$$
| \Lambda (f _ {1}, f _ {2}, f _ {3}) | \leqslant \| f _ {1} \| \| f _ {2} \| \| \widehat {f _ {3}} \| _ {\infty}.
$$

**c)** 设 $f \colon \mathbf{G} \to \mathbf{R}$ 是满足 $\sum f(x) = 0$ 的函数。存在一个仿射超平面 $\mathrm{H} \subset \mathrm{G}$ 使得

$$
\frac {1}{p ^ {k - 1}} \sum_ {x \in \mathrm{H}} f (x) \geqslant \frac {1}{2} \| \widehat {f} \| _ {\infty}
$$

（证明存在元素 $t \in \mathbf{G}$ 与 $\theta \in \mathbf{R}$，使得 $p^{-k} \sum_{x} f(x)(e_t(x) \exp(i\theta) + 1)$ 的实部等于 $\| \widehat{f} \|_{\infty}$。）

**d)** 设 A ⊂ G 不含长度为 3 的算术级数，即不存在 x ∈ A 与 h ∈ G = \{0\} 使得 x + h 与 x + 2h 也属于 A。证明存在一个仿射超平面 H ⊂ G 使得

$$
\frac {\operatorname{Card} (\mathrm{A} \cap \mathrm{H})}{\operatorname{Card} (\mathrm{H})} \geqslant \frac {\operatorname{Card} (\mathrm{A})}{\operatorname{Card} (\mathrm{G})} + \frac {1}{2} \left(\left(\frac {\operatorname{Card} (\mathrm{A})}{\operatorname{Card} (\mathrm{G})}\right) ^ {2} - \frac {1}{p ^ {k}}\right)
$$

（把前面的问题应用于 $f = \varphi_{A} - |A|/p^{k}$，其中 $\varphi_{A}$ 是 A 的特征函数。）

**e)** 设 A ⊂ G 不含长度为 3 的算术级数。证明 $\text{Card}(A) \leqslant 3p^{k}/k$（“关于 $F_{p}^{k}$ 的 Roth 定理 »）。

## 解答

**a)** $(x,h)\mapsto(x+h,x+2h)$ 可逆，故可把两个变量分开平均。令 $f_2=1$ 得第二式。

**b)** Fourier 展开后对 $x,h$ 求平均，正交关系只留下 $t_1+t_2+t_3=0$、$t_2+2t_3=0$，即 $(t,-2t,t)$。由 $p$ 奇数，$t\mapsto-2t$ 可逆，Cauchy–Schwarz 与 Plancherel 给所需不等式。

**c)** 若 $\widehat f=0$ 随便取超平面。否则使 $\Re(e^{i\theta}\mathbb E f(x)e_t(x))=\|\widehat f\|_\infty$，其中由均值零可知 $t\ne0$。$1+\Re(e^{i\theta}e_t(x))$ 非负且最多 $2$，在 $t\cdot x$ 的每个纤维上是常数。故某纤维均值至少 $\|\widehat f\|_\infty/2$（事实上权的总平均恰为 $1$，还可去掉 $1/2$）。

**d)** 记 $\alpha=|A|/|G|$、$q=|G|$。只有公差零的项，故 $\Lambda(1_A,1_A,1_A)=\alpha/q$。由 b) 并剔除 $t=0$，
$$
\alpha^3-\alpha/q\le\|\widehat f\|_\infty\sum_{t\ne0}|\widehat f(t)|^2
\le\alpha\|\widehat f\|_\infty.
$$
若 $\alpha>0$，结合 c) 即得；空集显然。

**e)** 归纳于 $k$。$k\le3$ 平凡。若 $k\ge4$ 而 $\alpha>3/k$，由 d) 有一个 $k-1$ 维超平面上的密度大于
$$
\frac3k+\frac12\left(\frac9{k^2}-3^{-k}\right)\ge\frac{3}{k-1}.
$$
末式因为 $(9/2)-3k/(k-1)\ge1/2$ 且 $k^2 3^{-k}\le1$。仿射识别保留非平凡三项等差数列，违反归纳假设。

---
