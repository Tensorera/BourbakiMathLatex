## 题面

设 $D$ 是一个体，$V$ 是 $D$ 上一个右向量空间。我们把 $V$ 视为环 $A = \operatorname{End}_D(V)$ 上的一个左模。

a) 证明 A-模 V 是投射的、有限生成的、忠实的且平衡的。证明 (D,A)-双模 $\mathrm{Hom}_{\mathrm{A}}(\mathrm{V},\mathrm{A}_{s})$ 与 $\mathrm{V}^{*}=\mathrm{Hom}_{\mathrm{D}}(\mathrm{V},\mathrm{D}_{d})$ 典范同构。

b) 证明 A-模 V 是生成模当且仅当 D-向量空间 V 的维数有限。

c) A-模 V 的迹理想是什么？

## 解答

零空间情形 $A=0$，所有结论按零环直接成立。以下 $V\ne0$，取 $v_0\in V$ 和 $\lambda_0\in V^*$ 使 $\lambda_0(v_0)=1$，令 $e(w)=v_0\lambda_0(w)$。

**a)** $e^2=e$，且 $Ae\to V$、$f\mapsto f(v_0)$ 是 $A$-同构，逆为 $v\mapsto(w\mapsto v\lambda_0(w))$。所以 $V$ 是循环投射模。它忠实由 $A$ 的定义。若 $u\in\operatorname{End}_A(V)$，有 $u(v_0)=e u(v_0)=v_0d$，$d\in D$。因每个 $v$ 为某个 $f(v_0)$，有 $u(v)=vd$。故双交换子恰为与这些右乘都交换的加法映射，即 $\operatorname{End}_D(V)=A$。

典范映射
$$
V^*\longrightarrow\operatorname{Hom}_A(V,A),\qquad
\lambda\longmapsto\bigl(v\mapsto (w\mapsto v\lambda(w))\bigr)
$$
保持左 $D$-作用及右 $A$-作用，前者在 $\operatorname{Hom}_A(V,A)$ 上通过 $v\mapsto vd$ 作预合成，后者通过在 $A$ 中右乘。若 $\varphi$ 为任一右边的映射，则 $\varphi(v_0)=e\varphi(v_0)$，故恰形如 $w\mapsto v_0\lambda(w)$，其中 $\lambda$ 唯一。$A$-线性于是给出所有 $v$ 上的上述公式，故为同构。

**b)、c)** 迹理想是上述映射的所有值之和，正是有限秩算子理想：每个值秩至多一，反过来有限秩算子用其像的一组有限基写为这类算子的和。生成性等价于迹理想包含 $1_A$，这恰在 $V$ 有限维时成立。

---
