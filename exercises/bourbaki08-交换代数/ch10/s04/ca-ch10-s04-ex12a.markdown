## 题面

**第 12 题** ¶

设 A 为正则局部环，M 为有限生成 A-模，且 A-模 End $_{A}$(M) 是自由的。我们旨在证明下列条件等价：

**(i)** A-模 M 是自由的；

**(ii)** A-模 M 是自反的；

**(iii)** $\operatorname{Ext}_{\mathrm{A}}^{1}(\mathbf{M},\mathbf{M}) = 0$

**a)** 证明蕴含关系 (iii) $\Rightarrow$ (ii)（利用 VII, § 4 习题 2）。

**b)** 证明逆蕴含（当 dim(A) ≤ 2 时利用习题 4，然后利用 § 1 习题 18 对 dim(A) 作归纳论证）。

**c)** 假设 $\dim(A) \leqslant 3$。证明蕴含关系 (ii) $\Rightarrow$ (i)（当 $\dim(A) \leqslant 2$ 时利用习题 4；若 $\dim(A) = 3$，注意 (ii) 蕴含 $\mathrm{dp}_{A}(M) \leqslant 1$，再注意 (iii) 与 $n^{\circ} 3$ 的注 2 蕴含 M 是投射的）。

**d)** 假设 M 是自反的。设 x 为 $m_{A} \setminus m_{A}^{2}$ 的一个元素；用 B 表示环 A/xA，用 N 表示 B-模 M/xM，用 $N^{*}$ 表示它的对偶。利用 b)，证明 B-模 $\operatorname{End}_{\mathbb{B}}(\mathbb{N})$ 是自由的，再证明 $\operatorname{End}_{\mathbb{B}}(\mathbb{N}^{*})$ 是自由的（由 VII, § 4, 第 2 节推出 $\operatorname{End}_{\mathbb{B}}(\mathbb{N}^{*})$ 与 $\operatorname{End}_{\mathbb{B}}(\mathbb{N})$ 的双对偶等同）。

**e)** 证明 (ii) 蕴含 (i)（对 A 的维数作归纳论证，设其 ≥ 4；采用 d) 的记号，归纳假设蕴含 B-模 N* 是自由的；由此并利用 § 1 习题 18 与第 4 节命题 7，推出 prof $_{A}$(Ext $^{1}_{A}$(M, B)) ≥ 1，再推出按归纳假设为有限长度的 Ext $^{1}_{A}$(M, A) 为零；断言 B-模 M*/xM* 与 N* 等同，从而是自由的，进而 A-模 M* 是自由的，最后 M 是自由的。）

**f)** 由这些结果推出环 A 是因子分解整环这一事实的另一证明。

## 解答

**a)** 先证 $M$ 无挠。若其挠子模 $T$ 非零，在 $T$ 的一个相伴素点局部化，$M$ 有剩余域商（Nakayama），$T$ 有剩余域子模，因此 $\operatorname{Hom}(M,T)$ 非零。它是 $\operatorname{End}M$ 的挠子模，和后者自由矛盾。现在 $M\hookrightarrow M^{**}$ 的余核 $C$ 支撑于余维至少二（高一环为 DVR）。应用 $\operatorname{Hom}(M,-)$ 及给定的 Ext 消失，得到
$$
0\to\operatorname{End}M\to\operatorname{Hom}(M,M^{**})\to\operatorname{Hom}(M,C)\to0.
$$
若 $C\ne0$，在其相伴素点同样得到最后一项的非零 socle。可是在该点，前两项深度均至少二：第一项自由，第二项由 $M^{**}$ 的深度及 §1 习题 18(a)。深度引理使最后一项深度至少一，矛盾。故 $C=0$。

**b)** 若维数至多二，自反模是第二 syzygy，由习题 4 自由。一般与 c)–e) 一起按维数归纳。低维局部化后 $M$ 仍自反、End 自由，故由低维结论 $M$ 在非极大点自由。因此 $\operatorname{Ext}^1(M,M)$ 的支撑只可能在极大点，非零时为有限长度。维数至少三时 $M$ 深度至少二而 End 自由深度至少三，§1 习题 18(b) 使该 Ext 深度至少一，故必为零。

**c)** $\dim A=3$ 时 $M$ 自反给深度至少二，故 $\operatorname{pd}M\le1$。若正好一，最小分解 $0\to F_1\to F_0\to M\to0$ 的微分系数在极大理想中且 $F_1\ne0$。则 $\operatorname{Hom}(F_0,M)\to\operatorname{Hom}(F_1,M)$ 取余核仍非零（模极大理想映射为零）。这与 (iii) 矛盾。故 $M$ 自由。

**d)** $x$ 在无挠模 $M$ 上正则。把 $\operatorname{Hom}(M,-)$ 用于 $0\to M\xrightarrow xM\to N\to0$，由 b) 得 $\operatorname{End}_B N=(\operatorname{End}_A M)/x$，自由。在 $B$ 的高至多一的素点，原先对应的 $A$ 局部环维数至多二，所以 $M$ 局部自由，$N$ 也自由。自然的取对偶映射 $\operatorname{End}_B N\to(\operatorname{End}_B N^*)^{\mathrm{op}}$ 在那里为同构。右侧是自反模（正规域上对有限模取到自反模的 Hom 仍自反，可按高一局部交或深度条件检验）；左侧自由，故高一同构延为全同构，给右侧自由。等价地，可识别为所述双对偶。

**e)** $N^*$ 自反且其 End 自由，由归纳假设它自由。因 $x$ 在 $M,A$ 上正则，原自由分解模 $x$ 后仍为分解，所以
$\operatorname{Ext}^1_A(M,B)=\operatorname{Ext}^1_B(N,B)$。
在 $B$ 上，$\dim B\ge3$ 且 $\operatorname{Hom}_B(N,B)=N^*$ 自由，故 §1 习题 18(b) 使这个 Ext 深度至少一。另一方面，$\operatorname{Ext}^1_A(M,A)$ 由低维局部化归纳有有限长度。系数正合列使其模 $x$ 的商嵌入 $\operatorname{Ext}^1_A(M,B)$，故商为零，由 Nakayama 得 $\operatorname{Ext}^1_A(M,A)=0$。同一正合列于是给 $M^*/xM^*\simeq N^*$。提升一组基到 $M^*$，给从自由模的满射；因 $x$ 在 $M^*$ 上正则，模 $x$ 后其核仍嵌入且为零，Nakayama 使核为零。故 $M^*$ 自由，继而自反 $M$ 自由。这样也完成 b) 所用的共同归纳。自由蕴涵自反及 Ext 消失，三者等价。

**f)** 正规局部整环中高一素理想为秩一自反模，且其 End 为 $A$：在高一处计算后将这些局部环在分式域中相交。对每个这样的理想用结论，得到它自由秩一，即主理想。因此 $A$ 唯一分解。

---
