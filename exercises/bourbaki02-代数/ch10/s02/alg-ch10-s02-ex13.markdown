## 题面

设 I 为一个有限集；我们用 $(e_i)_{i\in I}$ 表示 Z-模 $\mathbf{Z}^{(I)}$ 的典范基。我们称一个 A-模的 I-复形（相应地，I-预复形）为一个类型为 $\mathbf{Z}^{I}$ 的分次 A-模 C，配备一族 A-自同态 $(d_i)_{i\in I}$ ，使得 $d_i$ 的分次次数为 $(-e_i)$ ，满足：

$$
d _ {i} \circ d _ {i} = 0 \quad \text { for every } \quad i \in I;
$$

$$
d _ {i} \circ d _ {j} + d _ {j} \circ d _ {i} = 0 (\text { resp. } d _ {i} \circ d _ {j} = d _ {j} \circ d _ {i}) \quad \text { for } \quad i, j \in I.
$$

若 Card (I) = 1，则一个 I-复形就是一个复形；若 Card (I) = 2，则一个 I-复形就是一个双复形（习题 11）。若 $(\mathbf{C}, (d_i))$ 与 $(\mathbf{C}', (d_i'))$ 是两个 I-复形（相应地，I-预复形），则从 $(\mathbf{C}, (d_i))$ 到 $(\mathbf{C}', (d_i'))$ 的一个态射是一个次数为零的分次同态 $u: \mathbf{C} \to \mathbf{C}'$ ，使得 $d_i' \circ u = u \circ d_i$ 对所有 $i \in I$ 成立。

a) 设 (C, $(d_i)$ ) 为一个 I-复形。若赋予 C 由其分次导出的全分次（Z 型），证明 (C, $\sum_{i\in I}d_i$ ) 是一个 A-模复形，称为与 I-复形 (C, $(d_i)$ ) 相关联的复形。

证明 I-复形的态射诱导出相应复形的态射。

b) 设 C 是一个 I-预复形，并设 R 是 I 上的一个全序关系，记为 ≤。对于 $k = (k_i)_{i \in I}, x \in C_k$ 与 $i \in I$ ，我们设

$\delta_{i}(x) = (-1)^{\sum_{j < i} k_{j}} d_{i}(x)$ 。证明 $(C, (\delta_{i}))$ 是一个 I-复形，记为 $C_{R}$ 。

c) 设 $\mathbf{R}_{\alpha}, \mathbf{R}_{\beta}$ 为 I 上的两个全序关系，分别记为 $\leqslant_{\alpha}$ 与 $\leqslant_{\beta}$ 。设 $u_{\beta \alpha}$ 为 C 的自同态，由 $u(x) = (-1)^{\varepsilon(k)} x$ （对 $x \in \mathbf{C}_k$ ，其中 $\varepsilon(k) = \sum_{\substack{i < _{\alpha} j \\ j < _{\beta} i}} k_i k_j$ ）定义。证明 $u_{\beta \alpha}$ 是从 $\mathbf{C}_{\mathbf{R}_{\alpha}}$ 到 $\mathbf{C}_{\mathbf{R}_{\beta}}$ 的 I-复形的态射。

d) 设 S 为 I 上全体全序关系组成的集；我们在 S 上赋予平凡预序（即满足如下条件的预序： $R_{\alpha} \leqslant R_{\beta}$ ，无论 $R_{\alpha}, R_{\beta} \in S$ ）。证明系统 $(\mathbf{C}_{R\alpha}, u_{\alpha\beta})$ 是相对于 S 的 I-复形的投影系；其极限 C 是一个 I-复形，称为与 I-预复形 C 相关联的 I-复形。证明 I-预复形的每个态射都诱导出相关联 I-复形之间的一个态射。

## 解答

a) 每个 $d_i$ 的总次数为 $-1$，平方展开后自身平方与每对混合项都为零。一个态射与各项交换，故与总微分交换。

b) 记 $\ell_i(k)=\sum_{j<i}k_j$。由于 $\ell_i(k-e_i)=\ell_i(k)$，有 $\delta_i^2=0$。若 $i<j$，则 $\ell_i(k-e_j)=\ell_i(k)$ 而 $\ell_j(k-e_i)=\ell_j(k)-1$。故两个复合的符号相反，而 $d_i,d_j$ 交换，所以 $\delta_i,\delta_j$ 反交换。

c) 模 $2$，$\varepsilon(k)-\varepsilon(k-e_i)$ 是与 $i$ 构成逆序对的所有 $j$ 的 $k_j$ 之和。这正是两个次序下 $\ell_i(k)$ 的差。代入便得 $\delta_i^\beta u_{\beta\alpha}=u_{\beta\alpha}\delta_i^\alpha$。

d) 对每一无序对，三种次序间翻转的奇偶性相加，故 $u_{\gamma\beta}u_{\beta\alpha}=u_{\gamma\alpha}$，且 $u_{\alpha\alpha}=1$。这给出所述投影系，每个过渡映射均可逆。极限由互相兼容的族构成，投影到任一分量都是同构。预复形态射逐次保持每个双重符号，故与所有过渡映射交换，并诱导极限上的态射。

---
