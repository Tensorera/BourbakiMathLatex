## 题面

**第 16 题**

设 G 为在分离拓扑空间 E 上真作用的拓扑群。设 x 是 E 中一点，H 是它在 G 中的固定子群，S 是包含 x 且在 H 下稳定的 E 的子集。群 H 右作用于 $G \times S$，作用公式为 $(g, s).h = (gh, h^{-1}s)$，其中 $g \in G, h \in H, s \in S$；映射 $(g, s) \mapsto gs$ 通过取商诱导出从 $(\mathrm{G} \times \mathrm{S})/\mathrm{H}$ 到 X 的映射。若此映射是到 X 的某个开子集上的同胚，则称 S 是 x 处的横截集。

**a)** 证明，若 $\mathbf{G}$ 是离散的，则 $x$ 处存在一个横截集。

**b)** 设 F 是一个分离拓扑空间，G 在其上真作用；设 $f : E \to F$ 是与 G 的作用相容的连续映射，且 $f(x)$ 在 G 中的固定子群等于 H。证明，若 S 是 $f(x)$ 处的横截集，则 $f^{-1}(S)$ 是 x 处的横截集。

**c)** 设 N 是 G 的闭正规子群，$\pi: E \to E/N$ 是典则投影，T 是 E/N 上 G/N 作用下 $\pi(x)$ 处的横截集，且 $S \subset \pi^{-1}(T)$ 是 $\pi^{-1}(T)$ 上 HN 作用下 x 处的横截集。证明 S 是 E 中 x 处的横截集（对于 G 的作用）。

## 解答

**(a)** $H$ 紧，且 $G$ 离散，故 $H$ 有限。固有作用映射将闭集 $(G\setminus H)\times E$ 送到不含 $(x,x)$ 的闭集，故可取开邻域 $V$ 使 $gV\cap V=\varnothing$ 对 $g\notin H$ 成立。令 $S=\bigcap_{h\in H}hV$，则 $S$ 开、$H$ 稳定且仍有此性质。$G\times^H S\to GS$ 因传输性质单射，显然满射；又 $S$ 在 $E$ 开，故此映射开，得到同胚。

**(b)** 记 $U=GS$。开满射 $G\times S\to U$ 通过 $f:f^{-1}(U)\to U$ 拉回，仍是开满射；这个拉回空间经 $(g,s,y)\mapsto(g,g^{-1}y)$ 同胚于 $G\times f^{-1}(S)$。拉回映射的各纤维恰是右 $H$ 轨道（原映射的纤维即此），故诱导同胚 $G\times^H f^{-1}(S)\simeq f^{-1}(U)$。

**(c)** 写 $L=HN$，$\bar G=G/N$，$\bar L=L/N$。由 $\bar g\pi(x)=\pi(x)$ 等价于 $gx\in Nx$，$\bar L$ 确为 $\pi(x)$ 的固定子。设 $\bar U=\bar G T$，开满射 $G\times T\to\bar U$ 是 $G\times T\to\bar G\times T$ 与横截曲面给出的商映射的复合。沿 $\pi$ 拉回，在与 (b) 同样的坐标中得到开满射 $G\times\pi^{-1}(T)\to\pi^{-1}(\bar U)$，纤维恰为右 $L$ 轨道。令 $D=LS$，它是 $\pi^{-1}(T)$ 中的 $L$-稳定开集，$D\simeq L\times^H S$。于是 $G\times^L D$ 在 $G\times^L\pi^{-1}(T)$ 中开放，且
$$
G\times^L(L\times^H S)\simeq G\times^H S,\qquad [g,[l,s]]\longmapsto[gl,s].
$$
其连续逆为 $[g,s]\mapsto[g,[1,s]]$。故 $S$ 是所求横截曲面。

---
