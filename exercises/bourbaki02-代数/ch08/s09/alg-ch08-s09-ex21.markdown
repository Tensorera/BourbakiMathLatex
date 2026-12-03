## 题面

设 A 是一个环，$u: P \to M$ 是 A-模的一个满同态，N 是它的核。用 $\operatorname{End}_{\mathrm{A}}(\mathrm{P}; \mathrm{N})$（相应地，$\operatorname{Aut}_{\mathrm{A}}(\mathrm{P}; \mathrm{N})$）表示 P 的满足 $u(\mathrm{N}) \subset \mathrm{N}$ 的自同态 u 所成之环（相应地，自同构 u 所成之群）。

a) 定义一个正合列

$$
0 \to \mathrm{Hom} _ {\mathrm{A}} (\mathrm{P}, \mathrm{N}) \xrightarrow {i} \mathrm{End} _ {\mathrm{A}} (\mathrm{P}; \mathrm{N}) \xrightarrow {p} \mathrm{End} _ {\mathrm{A}} (\mathrm{M})
$$

其中 $i$ 的像是一个双边理想 $\mathfrak{I}$（环 $\operatorname{End}_{\mathrm{A}}(\mathrm{P};\mathrm{N})$ 的）。

b) 假设 $(P, u)$ 是 M 的一个投射覆盖。则 p 是满射，且诱导出一个满同态 $p' : \operatorname{Aut}_{\mathrm{A}}(\mathrm{P}; \mathrm{N}) \to \operatorname{Aut}_{\mathrm{A}}(\mathrm{M})$。我们有群的一个正合列

$$
0 \to 1 _ {\mathrm{P}} + \Im \to \mathrm{Aut} _ {\mathrm{A}} (\mathrm{P}; \mathrm{N}) \xrightarrow {p ^ {\prime}} \mathrm{Aut} _ {\mathrm{A}} (\mathrm{M}) \to 0;
$$

若 P 是自由的且 N 不约化为 0，则同态 $p'$ 不是单射。

## 解答

记原满射为 $\pi:P\to M$，以免与自同态符号混淆。

**a)** $i$ 将 $P\to N$ 与 $N\hookrightarrow P$ 复合，$p$ 将保持 $N$ 的自同态送到它诱导的 $P/N$ 上的自同态。$i$ 单射且 $\operatorname{im}i=\ker p$，因为诱导映射为零等价于像落在 $N$ 中。$p$ 为环同态，故该核为双边理想 $\mathfrak I$。

**b)** 投射性允许任意 $v:M\to M$ 沿 $\pi$ 提升为 $f:P\to P$，即 $\pi f=v\pi$，且自动保持 $N$，故 $p$ 满。若 $v$ 可逆，$f(P)+N=P$，而投射覆盖的核 $N$ 是小子模（和一个真子模不能为全模），因而 $f$ 满。$P$ 投射，故 $\ker f$ 为直因子；又 $\ker f\subset N$，小子模内不能有非零直因子，故 $f$ 可逆。由 $\pi f=v\pi$ 得 $f(N)=N$。因此 $p'$ 满，核正是那些形如 $1+i(h)$ 的同态，而这些同态由同一论证都是自同构，于是有群的正合列
$$
1\longrightarrow 1+\mathfrak I\longrightarrow\operatorname{Aut}_A(P;N)
\xrightarrow{p'}\operatorname{Aut}_A(M)\longrightarrow 1.
$$
这里 $\operatorname{Aut}_A(P;N)$ 要取满足 $f(N)=N$ 的稳定子，才能保证为群。只要求包含关系即使对覆盖也不足：在 $A=K[\epsilon]/(\epsilon^2)$ 上取 $P=\bigoplus_{j\in\mathbf Z}Ae_j$、$N=\bigoplus_{j\ge0}K\epsilon e_j$。$N\subset\epsilon P$ 为小子模，因为 $\epsilon^2=0$，所以 $P\to P/N$ 是投射覆盖；移位 $e_j\mapsto e_{j+1}$ 却将 $N$ 映到其真子模。最后，若 $P$ 自由且 $N\ne0$，可把某一基元送到 $N$ 中的非零元而其余送到零，得到非零 $h:P\to N$，故 $1+i(h)$ 是核中的非恒等自同构。

---
