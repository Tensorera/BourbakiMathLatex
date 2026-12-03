## 题面

¶ 设 A 是一个环，I 是一个 A-模。I 称为内射的，如果对每个由 A-线性映射组成的正合序列 $\mathrm{E}' \to \mathrm{E} \to \mathrm{E}''$ ，序列

$$
\operatorname{Hom} \left(\mathrm{E} ^ {\prime \prime}, \mathrm{I}\right)\rightarrow \operatorname{Hom} (\mathrm{E}, \mathrm{I}) \rightarrow \operatorname{Hom} \left(\mathrm{E} ^ {\prime}, \mathrm{I}\right)
$$

是正合的。

(a) 证明以下性质是等价的：

$(\alpha)$ I 是单射。

(β) 对每个由 A-线性映射组成的正合序列 $0 \rightarrow E' \rightarrow E \rightarrow E'' \rightarrow 0$ ，序列

$$
0 \rightarrow \operatorname{Hom} (\mathrm{E} ^ {\prime \prime}, \mathrm{I}) \rightarrow \operatorname{Hom} (\mathrm{E}, \mathrm{I}) \rightarrow \operatorname{Hom} (\mathrm{E} ^ {\prime}, \mathrm{I}) \rightarrow 0
$$

是正合的。

(γ) 对每个 A-模 M 及 M 的每个子模 N，从 N 到 I 的每个 A-线性映射都能延拓为从 M 到 I 的 A-线性映射。

(δ) 对于 A 的每个左理想 $\mathfrak{a}$ 以及每个 A-线性映射 $f: \mathfrak{a} \to \mathbf{I}$ ，存在一个元素 $b \in \mathbf{I}$ ，使得 $f(a) = ab$ 对所有 $a \in \mathfrak{a}$ 成立。

(ζ) I 是包含它的每个 A-模的一个直因子。

(θ) 对于每个 A-模 E，若 E 是 I 与一个单生成子模的和，则 I 是 E 的一个直因子。

为证明(δ)蕴含(γ)，需说明性质(δ)蕴含：若E是A-模，F是E的子模且E/F是单生成的，则F到I的每个线性映射都能延拓为E到I的线性映射。然后使用Zorn引理。为证明 (θ) 蕴含 (δ)，考虑 A-模 $A_{s} \times I = M$ 以及 M 的由元素 $(a, -f(a))$ （对于 $a \in \mathfrak{a}$ ）组成的子模 N，并将 (θ) 应用于商模 M/N。）

(b) 对于 Z-模 E 为内射模，其充要条件是：对所有 $x \in E$ 以及每个整数 $n \neq 0$ ，存在 $y \in E$ 使得 ny = x。特别地，Z-模 Q 和 Q/Z 是内射的。

## 解答

**(a)** (α) 的“单射”依本题定义读为“内射”。

(α) 蕴含 (γ)：对 $0\to N\hookrightarrow M$ 应用定义，得到 $\operatorname{Hom}(M,I)\to\operatorname{Hom}(N,I)\to0$ 正合。反过来，若 $E'\xrightarrow{u}E\xrightarrow{v}E''$ 在 $E$ 处正合，消去 $u(E')$ 的 $f:E\to I$ 先因子化为 $v(E)\to I$，再由 (γ) 延拓至 $E''$，即得到 (α)。(β) 等价于 (γ)，因为短正合列取反变 $\operatorname{Hom}$ 后左端和中间的正合性由商模的性质保证，最后一个满射正是延拓性。

(γ) 蕴含 (δ)：将 $f$ 延拓到 $A_s$ 后取 $b$ 为 $1$ 的像。反过来，在给定 $f:N\to I$ 的所有延拓中用 Zorn 引理取极大者 $g:U\to I$。若 $x\notin U$，$\mathfrak a=\{a:ax\in U\}$ 为左理想。由 (δ) 选 $b\in I$ 使 $g(ax)=ab$ 于 $\mathfrak a$ 上成立。于是 $u+ax\mapsto g(u)+ab$ 良定义，构成真延拓，矛盾。故 $U=M$，得到 (γ)。

(γ) 蕴含 (ζ)，因为可将 $\mathrm{id}_I$ 延拓到包含 $I$ 的模，得到收缩。(ζ) 立即蕴含 (θ)。由 (θ) 导出 (δ) 时，按提示取 $M=(A_s\oplus I)/\{(a,-f(a)):a\in\mathfrak a\}$。第二因子同构地嵌入 $M$，且与 $(1,0)$ 的像生成的子模之和是 $M$。取到 $I$ 的收缩 $r$，令 $b=r([(1,0)])$，则 $f(a)=r([(0,f(a))])=r([(a,0)])=ab$。

**(b)** 给定 $n\ne0$，$n\mathbb Z\to E$ 的同态由 $x=f(n)$ 决定，故 (δ) 正是 $ny=x$ 对所有 $x$ 可解。$\mathbb Q$ 对非零整数可除，故其商 $\mathbb Q/\mathbb Z$ 也可除，两者均内射。

---
