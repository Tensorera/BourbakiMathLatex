## 题面

¶ 设 G 为有限阶循环群。

a) 如果 M 是一个 $\mathbf{Z}^{(\mathbf{G})}$ -模，且 $q$ 是一个偶数（相应地，奇数）有理整数，则群 $\hat{\mathrm{H}}^q (\mathbf{G},\mathbf{M})$ 同构于 $\hat{\mathrm{H}}^0 (\mathbf{G},\mathbf{M})$ (相应地， $\hat{\mathrm{H}}^1 (\mathbf{G},\mathbf{M}))$ （参见习题 7）。

b) 我们用 $\mathcal{C}$ 表示由这样的有限型 $\mathbf{Z}^{(G)}$ -模 T 的类所构成的集合：群 $\hat{\mathrm{H}}^q (\mathbf{G},\mathbf{T})$ 对每一个 $q\in \mathbf{Z}$ 都是有限的；如果 $\mathbf{Z}^{(G)}$ -模 M 是 $\mathcal{C}$ 型的，我们设

$$
h (\mathrm{M}) = \operatorname{Card} \left(\mathrm{H} ^ {0} (\mathrm{G}, \mathrm{M})\right) / \operatorname{Card} \left(\mathrm{H} ^ {1} (\mathrm{G}, \mathrm{M})\right).
$$

设 $0 \to M' \to M \to M'' \to 0$ 为 $\mathbf{Z}^{(G)}$ -模的一个正合序列。证明：如果模 $M'$ , $M, M''$ 中有两个属于类型 $\mathcal{C}$ ，则第三个亦然，并且此时有 $h(M) = h(M') h(M'')$ 。特别地，函数 $h$ 定义了从 Grothendieck 群 $\mathbf{K}(\mathcal{C})$ 到乘法群 $\mathbf{Q}^*$ 的一个同态。c) 设 $M$ 为一个有限 $\mathbf{Z}^{(G)}$ -模。证明 $M$ 是 $\mathcal{C}$ 型的并且有 $h(M) = 1$ 。

d) 假设 G 的阶是素数 p。我们用 $\mathcal{C}'$ 表示由这样的有限生成 $\mathbf{Z}^{(G)}$ -模的类所构成的集合：在其中乘以 $p$ 的核和余核都是有限的；如果 M 是 $\mathcal{C}'$ 型的，我们设 $\varphi(M) = \text{Card (Coker } p_M)/\text{Card (Ker } p_M$ 。如 b) 中那样证明 $\varphi$ 定义了从 $\mathbf{K}(\mathcal{C}')$ 到 $\mathbf{Q}^*$ 的一个同态。

e) 证明 $\mathbf{K}(\mathcal{C}')$ 由具有以下性质之一的 $\mathbf{Z}^{(G)}$ -模 $T$ 的类生成：

(i) T 是有限的。

(ii) 乘以 $p$ 在T中是双射的。

(iii) T = Z 赋予 G 的平凡作用。

(iv) $\mathbf{T} = \mathbf{Z}^{(\mathbf{G})}$ .

(v) $\mathbf{T} = \mathbf{Q}_p / \mathbf{Z}_p$ （参见 TG, III, p. 84, 习题 23），赋予 G 的平凡作用。

(vi) $\mathrm{T} = \mathbf{Z}^{(\mathrm{G})}\otimes_{\mathbf{Z}}(\mathbf{Q}_p / \mathbf{Z}_p)$ .

（首先证明每个 $\mathbf{Z}^{(\mathrm{G})}$ -模若为 $\mathcal{C}'$ 型，则在 $\mathbf{K}(\mathcal{C}')$ 中都可以写成一个 $\mathbf{Z}^{(\mathrm{G})}$ -模（在 $\mathbf{Z}$ 上有限生成）与一个 $\mathbf{Z}^{(\mathrm{G})}$ -模（在其中乘以 $p$ 是满射的）之和。然后确定环 $\mathbf{Q}^{(\mathrm{G})}$ 和 $\mathbf{Q}_p^{(\mathrm{G})}$ 上单模的结构。）

g) 从前述内容推出， $\mathcal{C}' \subset \mathcal{C}$ ，并且如果 M 是一个 $\mathbf{Z}^{(G)}$ -模且为 $\mathcal{C}'$ 型，则有

$$
h (\mathbf {M}) ^ {p - 1} = \left(\varphi \left(\mathrm{H} ^ {0} (\mathbf {G}, \mathbf {M})\right)\right) ^ {p} / \varphi (\mathbf {M}).
$$

（在 $f$ ) 所考虑的六种情形中验证该公式。）

## 解答

记 $D=1-\sigma$、$N=1+\sigma+\cdots+\sigma^{|G|-1}$。商的定义中分子、分母应当用 Tate 群 $\hat H^0,\hat H^1$，例如平凡模 $\mathbb Z$ 的通常不变元群并不有限。此外，为使 (e) 的 (v)、(vi) 成为允许的对象，$\mathcal C,\mathcal C'$ 的有限性应施于所指定的群（Tate 群或乘 $p$ 的核、余核）。下面在这个范围内证明；若另限模有限生成，则同样结论由有限生成情形的 (i)、(iii)、(iv) 得出。

**(a)** 第 7 题的周期分解与 Tate 桥接给出所有偶数次为 $\ker D/NM$，所有奇数次为 $\ker N/DM$，包括 $0,-1$。

**(b)** 对短正合列用 Tate 长列与两周期性，得到交替经过三个偶数次群和三个奇数次群的六项循环正合列。若四个对应已知模的项有限，则另外两项也有限，因为各是两个有限子商的扩张。有限正合循环列中，按奇偶交替的群阶乘积相等（将每项的阶分为入像阶和出像阶），故 $h(M)=h(M')h(M'')$。这正给出 Grothendieck 群上的乘法同态。

**(c)** 若 $M$ 有限，周期公式的分子、分母都是有限的，且
$$
|\ker D|\,|DM|=|M|=|\ker N|\,|NM|.
$$
因此 $|\ker D/NM|=|\ker N/DM|$，得 $h(M)=1$。

**(d)** 对短正合列作乘 $p$ 的蛇引理，得到三个核和三个余核的六项正合列。两个模的各项若有限，第三个的两项也有限。有限群阶交替相乘给出 $\varphi(M)=\varphi(M')\varphi(M'')$。

**(e)** 对 $M\in\mathcal C'$，提升 $M/pM$ 的一组有限生成元，取它们的 $G$-轨道所生成的阿贝尔子群 $L$。则 $L$ 在 $\mathbb Z$ 上有限生成，$U=M/L$ 中乘 $p$ 满射，且由 (d) 的蛇引理知 $U[p]$ 有限。故只需处理这两种模。

对 $L$ 先除掉有限挠子群。由于 $\mathbb Q[C_p]\simeq\mathbb Q\times\mathbb Q(\zeta_p)$，其单模为平凡模及增广理想的有理化（$\Phi_p(X+1)$ 为 Eisenstein 多项式）。所以 $L\otimes\mathbb Q$ 可由若干平凡格及增广理想格有理化得到。清除分母，把该标准格嵌入 $L$，余核有限。增广理想格在 Grothendieck 群中的类为 $[\mathbb Z[G]]-[\mathbb Z]$，故所需为 (i)、(iii)、(iv)。

对 $U$，令 $T=U[p^\infty]$。乘 $p$ 在 $U/T$ 中双射，且 $T$ 为 $p$-可除，$T[p]$ 有限。选取 $T[p]$ 的基和逐级相容的 $p$ 次提升，归纳得到 $T[p^j]\simeq(\mathbb Z/p^j)^s$，其中 $s=\dim_{\mathbb F_p}T[p]$。因此 $T$ 由带 $G$-作用的有限秩自由 $\mathbb Z_p$-模 $L_p=\varprojlim_j T[p^j]$ 给出，有 $T\simeq (L_p\otimes_{\mathbb Z_p}\mathbb Q_p)/L_p$，其中逆极限的映射为乘 $p$。同一 Eisenstein 判据给出 $\mathbb Q_p[C_p]\simeq\mathbb Q_p\times\mathbb Q_p(\zeta_p)$。如有理格情形，可将 $L_p$ 与平凡格及 $\mathbb Z_p[G]$ 的增广理想格的直和比较，差一个有限指数。若 $L'_p\subseteq L_p$ 有有限指数，则 $V/L'_p\to V/L_p$ 的核有限，其中 $V=L_p\otimes\mathbb Q_p$，因此这种比较只差 (i)。平凡格给出 (v)；将 $\mathbb Z_p[G]$ 的增广短列与 $\mathbb Q_p/\mathbb Z_p$ 张量仍正合（该列在 $\mathbb Z_p$ 上分裂），故增广理想格给出 (vi) 与 (v) 之差。这样得到所列六种生成类。

**(g)** 所列模均有有限 Tate 群：(i) 由 (c)，(ii) 中群阶 $p$ 诱导零且乘 $p$ 为同构，(iii)、(v) 用周期公式，(iv)、(vi) 是诱导模。以上生成类的证明只用有限次正合列来分解，因此由 (b) 得 $\mathcal C'\subseteq\mathcal C$。

乘 $p$ 在 $M^G$ 的核包含于有限的 $M[p]$，而余核也有限：$M^G/(pM)^G$ 嵌入 $M/pM$，且 $(pM)^G/p(M^G)$ 嵌入 $H^1(G,M[p])$。对 $\mathcal C'$ 中的短正合列，取不变元所得尾端的余核嵌入有限群 $H^1(G,M')$，其 $\varphi$ 值为 $1$，故 $M\mapsto\varphi(M^G)$ 也定义乘法同态。

按 (i)–(vi) 的顺序，三元组 $(h(M),\varphi(M^G),\varphi(M))$ 分别是
$$
(1,1,1),\ (1,1,1),\ (p,p,p),\ (1,p,p^p),\
(p^{-1},p^{-1},p^{-1}),\ (1,p^{-1},p^{-p}).
$$
其中两个诱导模的不变元由常值坐标识别，且 $\mathbb Q_p/\mathbb Z_p$ 上乘 $p$ 满射、核阶为 $p$。各组三个数都满足所列公式，由这些类生成即对所有 $M$ 成立。

---
