## 题面

设 E 是一个 A-模的谱序列，它逼近一个分次 A-模 G（习题 14）。

a) 假设 $E_{2}^{p,q}=0$ 当 p\textless0。证明映射 $\alpha_{r}$ 对每个 q 诱导出单射的 A-同态：

$$
\mathrm{E} _ {\infty} ^ {0, q} \rightarrow \dots \rightarrow \mathrm{E} _ {3} ^ {0, q} \rightarrow \mathrm{E} _ {2} ^ {0, q}
$$

由此，通过与 $(\beta^{0q})^{-1}$ 复合以及与到商映射的复合，得到一个 A-同态 $\gamma^q: G^q \to E_2^{0,q}$ 。

b) 假设 $E_{2}^{pq} = 0$ 当 q &lt; 0。证明映射 $\alpha_{r}^{-1}$ 诱导出满射同态：

$$
\mathrm{E} _ {2} ^ {p, 0} \rightarrow \mathrm{E} _ {3} ^ {p, 0} \rightarrow \dots \rightarrow \mathrm{E} _ {\infty} ^ {p, 0}
$$

由此，通过与 $\beta^{p,0}$ 复合，得到一个 A-同态 $\delta^p:E_2^{p,0}\to G^p$ 。c) 我们假设 a) 和 b) 的假设均成立，即 $E_{2}^{pq} = 0$ （若 p &lt; 0 或 q &lt; 0）。证明序列

$$
0 \rightarrow \mathrm{E} _ {2} ^ {1, 0} \xrightarrow {\delta^ {1}} \mathrm{G} ^ {1} \xrightarrow {\gamma^ {1}} \mathrm{E} _ {2} ^ {0, 1} \xrightarrow {d _ {2}} \mathrm{E} _ {2} ^ {2, 0} \xrightarrow {\delta^ {2}} \mathrm{G} ^ {2}
$$

是正合的。

d) 假设 $\mathbf{E}_2^{pq} = 0$ （若 $p > 0$ 或 $q > 0$ ）；定义一个与 $c$ ) 中类似的正合列。

e) 假设存在整数 $r, d$ ，满足 $d \geqslant r \geqslant 2$ ，使得 $\mathrm{E}_{r}^{pq} = 0$ （若 $p \neq 0$ , $d$ ）。定义一个正合列：

$$
\dots \rightarrow \mathrm{E} _ {r} ^ {d, n - d} \rightarrow \mathrm{G} ^ {n} \rightarrow \mathrm{E} _ {r} ^ {0, n} \rightarrow \mathrm{E} _ {r} ^ {d, n + 1 - d} \rightarrow \mathrm{G} ^ {n + 1} \rightarrow \dots .
$$

若同样 $E_{r}^{pq} = 0$ （当 $q \neq 0$ , d），证明存在正合列：

$$
\dots \rightarrow \mathrm{E} _ {r} ^ {n, 0} \rightarrow \mathrm{G} ^ {n} \rightarrow \mathrm{E} _ {r} ^ {n - d, d} \rightarrow \mathrm{E} _ {r} ^ {n + 1, 0} \rightarrow \dots .
$$

f) 假设 $\mathbf{E}_2^{pq} = 0$ （若 $q \neq 0$ ）（相应地， $p \neq 0$ ）。证明同态

$$
\delta^ {n}: \mathrm{E} _ {2} ^ {n, 0} \rightarrow \mathrm{G} ^ {n} (\text { resp. } \gamma^ {n}: \mathrm{G} ^ {n} \rightarrow \mathrm{E} _ {2} ^ {0, n})
$$

对每个 n 都是双射。

## 解答

a) $p=0$ 列无进入微分，所以从一页到下一页只取循环，$\alpha_r^{-1}$ 给出所列包含。又 $p<0$ 时伴随分次为零，借过滤的穷尽性得 $F^0G^q=G^q$。商到 $\operatorname{gr}^0G^q$ 后经 $\beta^{-1}$ 和边包含即为 $\gamma^q$。

b) $q=0$ 行无离开微分，逐页只取边界商，最后是对所有进入边界的并取商。在总次数 $p$，过滤指标 $>p$ 的各分次为零，借分离性得 $F^{p+1}G^p=0$。故 $\beta$ 把稳定项等同于 $F^pG^p\subset G^p$，给出 $\delta^p$。

c) 在总次数一的稳定项只有 $(1,0)$ 与 $(0,1)$。前者等于 $E_2^{1,0}$，后者等于 $\ker(d_2:E_2^{0,1}\to E_2^{2,0})$。而 $E_\infty^{2,0}=\operatorname{coker}(d_2:E_2^{0,1}\to E_2^{2,0})$，它等同于 $F^2G^2$。把这些短正合列拼接即得所示五项序列。

d) 第三象限时 $q=0$ 行无进入微分，$p=0$ 列无离开微分。交换取商与包含的角色，同样得到
$$
G^{-2}\longrightarrow E_2^{-2,0}\xrightarrow{d_2}E_2^{0,-1}\longrightarrow G^{-1}\longrightarrow E_2^{-1,0}\longrightarrow0.
$$
其中 $E_\infty^{-2,0}=\ker d_2$ 是 $G^{-2}$ 的最低过滤商，$E_\infty^{0,-1}=\operatorname{coker}d_2$ 是 $G^{-1}$ 的最高过滤子模，余商等于 $E_2^{-1,0}$。

e) 两列的情形仅 $d_d$ 可能非零，从 $(0,n)$ 到 $(d,n+1-d)$。较高过滤商为其进入微分的余核，较低过滤商为离开微分的核。用 $\beta$ 对应 $0\to F^dG^n\to G^n\to G^n/F^dG^n\to0$ 的两端，逐次拼接即得第一列。两行的假设独立使用。此时仅 $d_{d+1}$ 可能非零，从 $(n-d,d)$ 到 $(n+1,0)$。底行位于较高过滤，顶行位于较低过滤，对其余核、核作同样的拼接得到第二列。

f) 在仅有一行或一列时所有微分为零，每个总次数只余一个过滤商。穷尽性与分离性使这个商成为整个 $G^n$，分别给出所称双射。

---
