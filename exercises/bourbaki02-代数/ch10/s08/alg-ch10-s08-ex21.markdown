## 题面

设 r 为 A 的根。证明以下条件等价：

α) A/r 是半单的，并且对 r 中元素的每一个序列 $(a_{n})_{n\geq1}$ ，存在一个整数 n 使得 $a_{1}\ldots a_{n}=0$ 。

β) 每个A-模都有投射覆盖。

$\gamma)$ 对于每个 A-模 M，我们有 $\mathrm{dpl}_{\mathbf{A}}(\mathbf{M}) = \mathrm{dp}_{\mathbf{A}}(\mathbf{M})(\mathbf{X}, p. 202, \text{exercise } 7)$ 。

δ) 对 A-模的每一个归纳系统 $(\mathbf{M}_{\alpha}, f_{\beta\alpha})_{\alpha \in I}$ ，我们有：

$$
\mathrm{dp} _ {\mathrm{A}} (\varinjlim \mathrm{M} _ {\alpha}) \leqslant \sup _ {\alpha \in I} \mathrm{dp} _ {\mathrm{A}} (\mathrm{M} _ {\alpha}).
$$

ε) 每个平坦的A-模都是投射的。

φ) A 的单生成右理想的每个递减序列都是平稳的。

(对于 $\alpha$ ）与 $\beta$ ）的等价性，参见 VIII，§ 8，习题 26。为证明 $\beta$ ）蕴含 $\gamma$ ），注意 M 具有一个极小投射分解 P，且 $P_n/rP_n$ 同构于 Tor $_n^A$ (A/r, M)。为证明 $\varepsilon) \Rightarrow \varphi$ ），设 $(l_n)_{n \geq 1}$ 是单生成右理想的一个递减序列，使得

$$
\mathrm{I} _ {n} = a _ {1} \dots a _ {n} \mathrm{A}, \quad \text { with } \quad a _ {i} \in \mathrm{A}.
$$

在自由模 $\mathbf{A}^{(\mathbf{N})}$ 中，考虑子模 $\mathbf{N}_p$ ，它由 $e_1 - a_1 e_2, \ldots, e_p - a_p e_{p+1}$ 生成。从 $\varepsilon$ ）推出 $\mathbf{N} = \bigcup \mathbf{N}_p$ 是 $\mathbf{A}^{(\mathbf{N})}$ 中的直和项；由此得出结论： $\mathrm{l}_{n+1} = \mathrm{l}_n$ （当 $n$ 足够大时）。

对于蕴含关系 $\varphi) \Rightarrow \alpha)$ ，使用 VIII，§ 9，习题 12。）

## 解答

记 $J=\operatorname{rad}A$。$\alpha\Leftrightarrow\beta$ 是第八章投射覆盖的判据。满足 $\alpha$ 时有任意模的 Nakayama 性质 $JL=L\Rightarrow L=0$：若 $L\ne0$，从一个非零元素开始，每次用 $JL=L$ 表达下一因子。可递归选得 $a_i\in J$、$z_n\in L$ 使 $a_1\cdots a_n z_n\ne0$，与 $\alpha$ 矛盾。

由 $\beta$，逐次取投射覆盖得极小投射分解 $P_\bullet\to M$。覆盖的核是小子模，故在 $\operatorname{rad}P_i=JP_i$ 中（后一个等式由将投射模补成自由模得出）。模 $J$ 后微分全零，因此 $\operatorname{Tor}_i^A(A/J,M)=P_i/JP_i$。当平坦维数为有限 $n$ 时，$P_{n+1}/JP_{n+1}=0$，由前述 Nakayama 性质得 $P_{n+1}=0$。这给出 $\gamma$。习题 7(c) 随即给出 $\gamma\Rightarrow\delta$；Govorov–Lazard 定理给出 $\delta\Rightarrow\varepsilon$。

现证 $\varepsilon\Rightarrow\varphi$。令 $a_1\cdots a_n A$ 是题设递降的链，记 $r_n=a_1\cdots a_n$。题给商 $Q=F/\bigcup_p N_p$ 是经右乘各 $a_i$ 的左自由秩一模序列的上极限，因而平坦及投射。记 $q_i$ 为 $e_i$ 的像，取截面 $s:Q\to F$，写 $s(q_1)=\sum_j b_j e_j$（有限和）。由 $s(q_1)=r_n s(q_{n+1})$ 知每个 $b_j\in r_nA$ 对所有 $n$ 成立。将 $\sum_j b_j q_j=q_1$ 在某个足够大的有限阶段 $k$ 实现，得到
$$
r_{k-1}=\sum_j b_j\, a_j\cdots a_{k-1}.
$$
故 $r_{k-1}\in r_nA$ 对所有 $n$ 成立，链稳定。

最后设 $\varphi$ 成立。对 $a_i\in J$，前缀生成的右理想列稳定，故对某个 $n$ 有 $r_n=r_n a_{n+1}b$。$1-a_{n+1}b$ 可逆，得 $r_n=0$。商 $A/J$ 保持主右理想的递降链条件：将生成元开始取一并逐步取乘子提升即可。半本原环 $A/J$ 是半素环，因而由第八章半素环主理想递降链判据的右侧版本，$A/J$ 半单。故得到 $\alpha$。

---
