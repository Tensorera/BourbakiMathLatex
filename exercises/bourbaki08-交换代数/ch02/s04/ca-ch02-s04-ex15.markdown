## 题面

**第 15 题** ¶

设 A 是一个环，a 是 A 的一个有限生成理想。证明下列性质等价：(α) $a^{2} = a$ ；(β) A 由一个幂等元生成；(γ) V(a) 在 X = Spec(A) 中既开又闭，且 a 在满足 r(b) = r(a) 的诸理想 b 中是最小的（利用 § 2 命题 4 的推论 3）。给出一个例子，其中 $a^{2} = a$ ，a 不是有限生成的，且不含幂等元（参看 § 2 习题 15）。

## 解答

在 $(\beta)$ 中，“由一个幂等元生成”的主语应为 $\mathfrak a$。

若 $\mathfrak a^2=\mathfrak a$，取有限生成元 $a_i$，把 $a_i$ 写成 $\sum_j c_{ij}a_j$，$c_{ij}\in\mathfrak a$。伴随矩阵给 $\det(1-(c_{ij}))\mathfrak a=0$。行列式可写 $1-e$，其中 $e\in\mathfrak a$；于是 $ex=x$ 对 $x\in\mathfrak a$ 成立，特别 $e^2=e$，且 $\mathfrak a=(e)$。

若 $\mathfrak a=(e)$，$V(e)=D(1-e)$，故开闭。若 $\sqrt{\mathfrak b}=\sqrt{\mathfrak a}$，则 $e\in\sqrt{\mathfrak b}$，而幂等性给 $e=e^n\in\mathfrak b$，故 $\mathfrak a\subseteq\mathfrak b$。

反之，开闭子集 $V(\mathfrak a)$ 可写成 $V(e)$，其中 $e$ 幂等。具体地，将其补写成 $V(I)$，由不交取 $a\in\mathfrak a,b\in I$ 使 $a+b=1$。谱是两闭集的并，故 $ab$ 幂零。选 $n$ 使 $a^nb^n=0$，而由展开 $(a+b)^{2n-1}$ 知 $(a^n)$ 与 $(b^n)$ 互素。中国剩余定理给 $e$ 模 $(a^n)$ 为 $0$、模 $(b^n)$ 为 $1$，并且因两理想的积为零得 $e^2=e$。$V(e)=V(a)=V(\mathfrak a)$，由 $(\gamma)$ 的极小性 $\mathfrak a\subseteq(e)$；反向因 $e$ 幂等且 $e\in\sqrt{\mathfrak a}$ 成立。

例取 §2 练习 12(c) 的有理值赋值环，$\mathfrak m$ 为其非零正值元素和零组成的极大理想。任一非零 $x\in\mathfrak m$ 可写 $t^\varepsilon(x/t^\varepsilon)$，取 $0<\varepsilon<v(x)$，两因子都在 $\mathfrak m$，故 $\mathfrak m^2=\mathfrak m$。值任意接近零说明它非有限生成，而整环内它不含非零幂等元。

---
