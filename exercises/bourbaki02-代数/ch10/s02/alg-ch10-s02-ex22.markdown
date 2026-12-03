## 题面

我们沿用前一习题的约定；若 M 是一个 A-模， $\nabla$ 为 M 上的一个联络且若 $X \in D_k(A)$ ，我们用 $\nabla_X$ 表示 M 的 $k$ -自同态 $(1_M \otimes X) \circ \nabla$ 。

a) 设 $\mathbf{M}_1, \mathbf{M}_2$ 为两个 A-模，分别配备联络 $^1\nabla$ , $^2\nabla$ ；证明可以如下定义 $\nabla$ （ $\mathbf{M}_1 \oplus \mathbf{M}_2$ （相应地， $\mathbf{M}_1 \otimes_{\mathbf{A}} \mathbf{M}_2$ ，相应地， $\operatorname{Hom}_{\mathbf{A}}(\mathbf{M}_1, \mathbf{M}_2)$ ）上的一个联络），通过设定： $\nabla(m_1 + m_2) = ^1\nabla(m_1) + ^2\nabla(m_2)$ （当 $m_1 \in \mathbf{M}_1$ , $m_2 \in \mathbf{M}_2$ ）（相应地， $\nabla_{\mathbf{X}}(m_1 \otimes m_2)) = ^1\nabla_{\mathbf{X}}(m_1) \otimes m_2 + m_1 \otimes ^2\nabla_{\mathbf{X}}(m_2)$ 当 $\mathbf{X} \in \mathbf{D}_k(\mathbf{A})$ , $m_1 \in \mathbf{M}_1$ 与 $m_2 \in \mathbf{M}_2$ ，相应地， $\nabla_{\mathbf{X}}(u) = ^2\nabla_{\mathbf{X}} \circ u - u \circ ^1\nabla_{\mathbf{X}}$ 当 $\mathbf{X} \in \mathbf{D}_k(\mathbf{A})$ , $u \in \operatorname{Hom}_{\mathbf{A}}(\mathbf{M}_1, \mathbf{M}_2)$ 。

b) 设 M 为一个 A-模， $\nabla: \mathbf{M} \to \mathbf{M} \otimes_{\mathbf{A}} \Omega_{\mathbf{A}/k}^{1}$ 为 M 上的一个联络。若 X, Y ∈ D $_{k}$ (A)，我们用 R(X, Y) 表示 M 的如下 A-自同态：R(X, Y)(m) = &lt; R(m), X ∧ Y> 对所有 m ∈ M 成立。证明公式：R(X, Y) = [∇X, ∇Y] - ∇[X,Y] （利用习题 21）。

c) 假设 A-模 M 是投射的，从而曲率同态 R 被等同于 $\operatorname{End}_{\mathbf{A}}(\mathbf{M}) \otimes_{\mathbf{A}} \Omega_{\mathbf{A}/k}^{2}$ 的一个元素。若给 $\operatorname{End}_{\mathbf{A}}(\mathbf{M})$ 配备 $\nabla$ （在 $a$ ) 中定义的联络），证明有 $\nabla^{2}\mathbf{R} = 0$ 。

## 解答

a) 直和联络逐项作用。张量积上取两联络之和并将微分形式移到最后一项，两个 Leibniz 规则保证它在 $am_1\otimes m_2=m_1\otimes am_2$ 上相容，且满足联络的 Leibniz 规则。对 Hom，公式首先给出自然的
$$
u\longmapsto \nabla_2 u-(u\otimes1)\nabla_1
\quad\text{于}\quad
\operatorname{Hom}_A(M_1,M_2\otimes_A\Omega^1).
$$
对输入 $m$ 的 $da$ 项消去，所以这个值确为 $A$ 线性于 $m$。对 $u$ 乘 $a$ 则留下 $u\otimes da$，正是所需 Leibniz 项。若 $M_1$ 有限投射，自然映射 $\operatorname{Hom}_A(M_1,M_2)\otimes\Omega^1\to\operatorname{Hom}_A(M_1,M_2\otimes\Omega^1)$ 为同构，给出真正的 Hom 联络，求值即题式。在任意模的情形不能保证该值来自这个张量积。比如 $A=k[x_i:i\ge1]$，两个模均为以 $e_i$ 为基的无限秩自由模，第一个取平凡联络，第二个令 $\nabla e_i=e_i\otimes dx_i$。在 $u=1$ 处，所得映射需要所有 $dx_i$，而张量中的有限和只可能使用有限多个 $dx_i$。

b) 写 $\nabla m=\sum m_j\otimes\omega_j$。其下一次联络为 $\sum \nabla m_j\,\omega_j+m_j\otimes d\omega_j$。在 $(X,Y)$ 上求值并应用习题 21 的 $p=1$ 式，第一部分给出分别在 $\nabla_Y m$、$\nabla_X m$ 上求导而未作用于系数的项，第二部分给出作用于系数的项及 $-\sum m_j\omega_j([X,Y])$。合计便是 $[\nabla_X,\nabla_Y]m-\nabla_{[X,Y]}m$。

c) 在有限投射的条件下，识别曲率与 $\operatorname{End}_A(M)\otimes_A\Omega^2$ 的元素。扩展联络在齐次形式值算子 $T$ 上对应分次交换子 $\nabla T-(-1)^{\deg T}T\nabla$，这由 a) 与外形式上的 Leibniz 法则给出。取 $T=R=\nabla\circ\nabla$，得到 $\nabla R-R\nabla=0$，即 Bianchi 恒等式，题中的上标 $2$ 表示它作用于二次形式。该交换子恒等式对任意 $M$ 的形式值算子都成立。仅有投射性时，题中的张量识别可能失败。例如在 $A=k[x_i,y_i:i\ge1]$ 上取自由模，令 $\nabla e_i=e_i\otimes x_i\,dy_i$，则 $R(e_i)=e_i\otimes dx_i\wedge dy_i$，所需的微分基项无限，无法由张量积中的有限和表示。

---
