## 题面

**第 7 题**

设 p 是一个素数。证明下列条件等价：(i) p 不整除 $\pi_{1}(G)$ 的挠子群的阶；

**(ii)** 对 G 的每个阶为 p 的元素 g，g 在 G 中的中心化子都是连通的；(iii) G 的每个同构于 $(\mathbf{Z}/p\mathbf{Z})^{2}$ 的子群都包含于一个极大环面。

（为证明 (i) $\Longrightarrow$ (ii)，利用习题 3 $c$)；为证明 (iii) $\Longrightarrow$ (i)，利用习题 6。）

## 解答

**(i) $\Rightarrow$ (ii).** 若 $g^p=1$，则 $\sigma=\operatorname{Int}(g)$ 满足 $\sigma^p=1$，且在普适覆盖核 $\pi$ 上的作用为恒等。习题 3 c) 的范数计算在此适用，给出 $\pi_0(Z_G(g))$ 嵌入 $\pi[p]$。由 (i)，后者平凡。

**(ii) $\Rightarrow$ (iii).** 对 $F=\langle g,h\rangle$ 取两个独立生成元，$Z_G(g)$ 连通。选其中包含 $h$ 的极大环面；因 $g$ 是此连通群的中心元，该环面也包含 $g$。它还是 $G$ 的极大环面，因为 $Z_G(g)$ 含有 $G$ 的一个极大环面。

**(iii) $\Rightarrow$ (i).** 若普适覆盖核 $\pi$ 含一个阶 $p$ 的 $z$，则在普适覆盖的分解 $V\times G_{\rm sc}$ 中，$z$ 位于紧单连通半单因子。习题 6 给出 $u,v$，交换子为 $z$，且 $u^p,v^p\in\langle z\rangle$。它们在 $G$ 中的像交换且各阶整除 $p$；若 $u^a v^b\in\pi$，分别与 $u,v$ 取交换子便迫使 $p\mid a$ 且 $p\mid b$。故这两个像生成一个 $(\mathbb Z/p)^2$。任何极大环面在普适覆盖中的原像都交换：在该直积分解中，原像是 $V$ 与 $G_{\rm sc}$ 的一个极大环面的直积。若上述秩二群包含于极大环面，则 $u,v$ 也交换，与 $[v,u]=z\ne1$ 矛盾。

---
