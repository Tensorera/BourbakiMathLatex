## 题面

¶ a) 设 n 为整数 ≥ 0，设 (Mα)α ∈ I 是 A-模的一个归纳系，并设 M 为其归纳极限。假设 Card (I) ≤ Nn（E，III，第 87 页，习题 10），且存在整数 r 使得对每个 α ∈ I 有 dpA(Mα) ≤ r。证明 dpA(M) ≤ r + n + 1（通过对 n 归纳论证，利用习题 18，a) 和习题 17）。

b) 我们假设 A 的每个左理想都由一个基数为 $\leqslant \aleph_{n}$ 的元素族生成。证明我们有 dp $_{A}$ (M) $\leqslant$ dpl $_{A}$ (M) + n + 1，对每个由基数为 $\leqslant \aleph_{n}$ 的元素族生成的 A-模 M 成立。由此推出不等式

$$
\mathrm{dh} (\mathbf {A}) \leqslant \mathrm{td} (\mathbf {A}) + n + 1 \quad \text { and } \quad | \mathrm{dh} (\mathbf {A}) - \mathrm{dh} (\dot {\mathbf {A}} ^ {\circ}) | \leqslant n + 1.
$$

## 解答

**a)** 对 $n$ 归纳，$n=0$ 由习题 18(a)。令 $\kappa=\aleph_{n-1}$。若指标集基数至多 $\kappa$，直接用归纳假设。否则将其枚举为长度 $\kappa^+=\aleph_n$ 的序列，构造连续递增的有向子集 $I_\alpha$，各基数至多 $\kappa$，并的全体为 $I$。在后继步加上下一指标并逐轮补入每对元素的一个上界；在极限步取并。令 $N_\alpha=\varinjlim_{i\in I_\alpha}M_i$，则 $\operatorname{dp}_A N_\alpha\le r+n$，且在极限位次 $N_\alpha=\varinjlim_{\beta<\alpha} N_\beta$。

考虑 $K=\ker(\bigoplus_\alpha N_\alpha\to M)$，令 $K_\alpha=\ker(\bigoplus_{\beta\le\alpha}N_\beta\to N_\alpha)$。$K=\bigcup_\alpha K_\alpha$，因为有限坐标和在 $M$ 中为零的关系会在某个阶段成立。利用最后一个坐标，$K_\alpha$ 与 $\bigoplus_{\beta<\alpha}N_\beta$ 同构：给定前面诸坐标，最后一项由它们在 $N_\alpha$ 中的像之负和确定。此同构把前面各 $K_\gamma$ 的并变为转移关系的子模，故
$$
K_\alpha/\bigcup_{\gamma<\alpha}K_\gamma\simeq
\varinjlim_{\beta<\alpha}N_\beta .
$$
该上极限在后继位次是前一项，在极限位次是 $N_\alpha$，故投射维数至多 $r+n$（初始位次为零模）。对 $K$ 用习题 17(a) 得同一上界，再由短正合列得 $\operatorname{dp}_A M\le r+n+1$。

**b)** 置 $\lambda=\aleph_n$。按自由基的良序坐标截取任一秩至多 $\lambda$ 的自由模的子模，相继商为左理想，各可提升至多 $\lambda$ 个生成元。利用 $\lambda\cdot\lambda=\lambda$，得每个该类子模都可由至多 $\lambda$ 个元素生成。于是题中 $M$ 有自由分解且每项生成元、每个合冲模的表示数据均至多 $\lambda$。

对这样的平坦合冲模，在 Govorov–Lazard 分解中分别选择生成元的提升和关系消失的见证指标，至多 $\lambda$ 个指标。补成基数仍至多 $\lambda$ 的有向子集，按习题 18(b) 的同一构造使该平坦模成为所得上极限的直和项。由 a) 其投射维数至多 $n+1$。应用于第 $\operatorname{dpl}_A M$ 个合冲模得第一式，对循环模块取上确界得 $\operatorname{dh}(A)\le\operatorname{td}(A)+n+1$。

若在右侧也假设理想的同一生成元上界，对反环重复即得两侧维数的差至多 $n+1$，或两侧同时无穷。在仅有左侧假设时，印本最后一式不成立。Jategaonkar 的左诺特整环例子允许左维数为 $1$ 而右维数为任意指定的正整数，可取大于 $n+2$。[Jategaonkar 的构造](https://www.academia.edu/107933326/A_counter_example_in_ring_theory_and_homological_algebra)

---
