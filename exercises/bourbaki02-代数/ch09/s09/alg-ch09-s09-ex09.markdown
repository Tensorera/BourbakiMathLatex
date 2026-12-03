## 题面

¶ 设 A 是特征 2 的体，E 是维数为有限偶数 2r 的向量空间，Q 是 E 上的非退化二次型。

a) 设 $(e_i)$ 是 E 关于与 Q 相伴的交错双线性型 $\Phi$ 的一个辛基（§ 5，第 1 小节）。证明元素

$$
z = e _ {1} e _ {2} + e _ {3} e _ {4} + \dots + e _ {2 r - 1} e _ {2 r}
$$

（C $^{+}$ (Q) 中的）与单位元一起构成 C $^{+}$ 的中心 Z 的一个基。要使 Z 是两个域的直和，必须且只需元素

$$
\Delta (Q) = Q \left(e _ {1}\right) Q \left(e _ {2}\right) + Q \left(e _ {3}\right) Q \left(e _ {4}\right) + \dots + Q \left(e _ {2 r - 1}\right) Q \left(e _ {2 r}\right)
$$

（称为 Q 关于辛基 $(e_{i})$ 的伪判别式）具有形式 $\lambda^{2} + \lambda$ ，其中 $\lambda \in A$ 。

b) 设 $u$ 是关于 $\Phi$ 的一个相似变换（ $\S 6$ ，第 5 小节），其乘子为 $\mu(u)$ ，并令 $Q_{1}(x) = Q(u(x))$ 。我们置

$$
u (e _ {2 i - 1}) = \sum_ {j = 1} ^ {r} a _ {i j} e _ {2 j - 1} + \sum_ {j = 1} ^ {r} b _ {i j} e _ {2 j},
$$

$$
u (e _ {2 i}) = \sum_ {j = 1} ^ {r} c _ {i j} e _ {2 j - 1} + \sum_ {j = 1} ^ {r} d _ {i j} e _ {2 j},
$$

以及 $\mathrm{Q}(e_{2i - 1}) = \alpha_i, \mathrm{Q}(e_{2i}) = \beta_i (1 \leqslant i \leqslant r)$ 。证明我们有

$$
\Delta (\mathrm{Q} _ {1}) = (\mu (u)) ^ {2} \Delta (\mathrm{Q}) + (\mathrm{D} (u)) ^ {2} + \mu (u) \mathrm{D} (u)
$$

其中

$$
\mathbf {D} (u) = \sum_ {i, j} (\alpha_ {j} a _ {i j} c _ {i j} + \beta_ {j} b _ {i j} d _ {i j} + b _ {i j} c _ {i j})
$$

（u 关于基 $(e_{i})$ 的迪克森不变量）。（注意元素

$$
(\mu (u)) ^ {- 1} (u (e _ {1}) u (e _ {2}) + u (e _ {3}) u (e _ {4}) + \dots + u (e _ {2 r - 1}) u (e _ {2 r}))
$$

属于 Z。）要使 $u$ 是 Q 的一个相似变换（§ 4，习题 9）且其乘子为 $\mu(u)$ ，必须且只需 D(u) = 0 或 D(u) = $\mu(u)$ ；Q 的满足 D(u) = 0 的相似变换称为正相似变换。

c) 证明：若 v 是关于 $\Phi$ 的一个相似变换，u 是 Q 的一个相似变换，则有

$$
\mathrm{D} (u v) = \mu (v) \mathrm{D} (u) + \mu (u) \mathrm{D} (v)
$$

（考虑 $\varrho$ 关于由诸 $u(e_{2i-1})$ 与 $(\mu(u))^{-1}u(e_{2i})$ （对 $1 \leqslant i \leqslant r$）所构成的辛基的迪克森不变量）。由此推出，Q 的正相似变换构成 Q 的相似变换群中指数为 2 的一个正规子群。

d) 若 $u$ 是关于与 E 中一个非奇异向量正交的超平面的对称（变换），证明 $\mathrm{D}(u)=1$ 。由此推出，群 $\varphi(\mathrm{G}^{+})$ （第 5 小节的记号）就是 § 6 习题 28 c) 中定义的群 $\mathbf{SO}(\mathrm{Q})$ 。

e) 设 $u \in \mathbf{O}(Q)$ ，并设 $\Lambda$ 代数闭。证明：要使 $u \in \mathbf{SO}(Q)$ ，必须且只需模 $E_u$ 的初等因子的个数为偶数。（在 § 5 习题 15 的记号下，首先注意，若 $p, q$ 是 $u$ 的极小多项式的两个不同的不可约因子，则 $G(p, q)$ 所分解成的诸不可分解子模的个数等于 $G(q, p)$ 所分解成的诸不可分解子模的个数。另一方面注意，$G(p, p) = \{0\}$ 除去 $p = X - 1$ 的情形。最后证明可化归到 $E_u$ 等于 $G(p, p)$ （其中 $p = X - 1$ ）且不可分解的情形。这时存在 E 的一个辛基 ( $e_i$ )，使得 $e_1, e_3, \ldots, e_{2k-1}$ 构成 $(p(u))^{2r-k}(E)$ 的一个基（对 $1 \leqslant k \leqslant r$ ）；证明 $e_1, e_3, \ldots, e_{2r-3}$ 都是奇异向量，并由此断定 $D(u) = 1$ 。）

## 解答

写 $p_i=e_{2i-1}$、$q_i=e_{2i}$。下文取 $r>0$；零维情形下 $C^+=A$，中心的基和指数二应相应排除。

**(a)** 对 $z_i=p_iq_i$，关系 $q_ip_i=p_iq_i+1$ 给出 $z_i^2+z_i=\alpha_i\beta_i$。不同的 $z_i$ 交换。由同一关系 $[z,x]=x$ 对 $x\in E$ 成立，故 $z=\sum z_i$ 与所有偶词交换。Clifford 基定理说明 $1,z$ 线性无关；第 4 小节定理 2 的推论说明偶部的中心为二维。因此 $Z=A[z]\simeq A[T]/(T^2+T+\Delta(Q))$。这个多项式可分，故 $Z$ 分裂当且仅当 $\Delta(Q)=\lambda^2+\lambda$。

**(b)** 写 $\mu=\mu(u)$ 和 $t_u=\sum_i u(p_i)u(q_i)$。因为 $u(p_i),\mu^{-1}u(q_i)$ 构成辛基，有 $[t_u,x]=\mu x$，故 $t_u-\mu z$ 在全 Clifford 代数的中心 $A$ 中。按卷标顺序将各乘积写成 Clifford 基的线性组合，其常数项来自 $p_j^2=\alpha_j$、$q_j^2=\beta_j$ 和 $q_jp_j=p_jq_j+1$，正是题示 $D(u)$。又按 (a) 的计算，$t_u^2+\mu t_u=\Delta(Q_1)$，于是代入 $t_u=\mu z+D(u)$ 得所求公式。如果 $u$ 是 $Q$ 的相似变换，则 $Q_1=\mu Q$，故 $D(u)$ 只能为 $0$ 或 $\mu$。题面的逆命题对一般辛相似变换不成立。例如令 $Q(ap+bq)=ab$，并令 $u(p)=p,\ u(q)=p+q$。则 $\mu=1,D(u)=0$，但 $Q(u(q))=1\ne Q(q)$。

**(c)** 对 $Q$ 的相似变换 $u$，习题 12 的偶部自同构在二向量乘积上的公式为 $\bar u(xy)=\mu(u)^{-1}u(x)u(y)$。于是 $\bar u(z)=z+D(u)/\mu(u)$，且 $\bar u(t_v)=\mu(u)^{-1}t_{uv}$。对 $t_v=\mu(v)z+D(v)$ 应用 $\bar u$ 即得所给等式。因此 $D(u)/\mu(u)$ 是到 $(\mathbf F_2,+)$ 的同态；(d) 给出它满射，所求子群即其核。

**(d)** 对 $Q(x)\ne0$，以 $x$ 共轭给出对称 $y\mapsto y+\Phi(x,y)x/Q(x)$。由 $[z,x]=x$，共轭把 $z$ 变成 $z+1$，故 $D=1$。第 5 小节定理 4 给出所有正交变换都可由某 $s\in G$ 实现，且该定理的引理 5 说明 $s$ 齐次。导子 $[z,-]$ 在偶部为零，在奇部为恒等，故该变换的 $D$ 正是 $s$ 的奇偶性。于是 $\varphi(G^+)=\ker D$。在 §6 习题 28(c) 的假设 $A\ne\mathbf F_2$ 下，对称生成全正交群，故此核就是 $\mathbf{SO}(Q)$。在 $\mathbf F_2$ 上，$\ker D$ 仍给出旋转群的定义。

**(e)** 写 $R=\operatorname{im}(u-1)$，$S=\ker(u-1)$，则 $R=S^\perp$。左乘对称 $s_x$ 后，$u-1$ 变成 $(u-1)+x\ell$，其中 $\ell(y)=\Phi(x,u(y))/Q(x)$。若 $x\notin R$，则 $\ell$ 在 $S$ 上非零，秩增加一。若 $x\in R$，则 $\ell$ 在 $S$ 上为零，且对 $(u-1)y_0=x$ 有 $\ell(y_0)=1$，因为 $Q(x)=\Phi(u(y_0),y_0)$。于是秩减一：在 $R$ 上后复合的映射为 $v\mapsto v+\ell'(v)x$，其核为 $Ax$。因此由对称生成性，$D(u)\equiv\operatorname{rank}(u-1)\pmod2$。在代数闭域上，特征值 $\lambda\ne1$ 的 Jordan 块与 $\lambda^{-1}$ 的块成对：由不变非退化配对，$u$ 相似于其逆的转置，且逆转置取倒数特征值、保持块大小。特征 $2$ 时 $\lambda\ne1$ 不会等于 $\lambda^{-1}$。特征值 $1$ 的块数为 $\dim S$，其奇偶性因 $\dim E$ 为偶数而等于 $\operatorname{rank}(u-1)$ 的奇偶性。这就得到充要条件。

---
