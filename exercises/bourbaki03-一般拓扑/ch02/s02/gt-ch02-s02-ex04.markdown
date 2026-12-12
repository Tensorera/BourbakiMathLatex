## 题面

a) 设 $\mathfrak{U}$ 与 $\mathfrak{U}'$ 是同一个非空集 $\mathbf{X}$ 上两个一致结构的一致邻域滤子。证明滤子 $\mathfrak{U}$ 与 $\mathfrak{U}'$ 的交是 $\mathbf{X}$ 上某个一致结构的一致邻域滤子，当且仅当对每个 $\mathbf{V} \in \mathfrak{U}$ 与 $\mathbf{V}' \in \mathfrak{U}'$，存在 $\mathbf{W} \in \mathfrak{U}$ 与 $\mathbf{W}' \in \mathfrak{U}'$ 使 $\mathbf{WW}' \subset \mathbf{V} \cup \mathbf{V}'$。

b) 给出两个一致邻域滤子 $\mathcal{U}_{\overline{\omega}}$、$\mathcal{U}_{\overline{\omega}'}$ 的例子，它们各由 X 的一个有限分拆定义（第 5 目的例），且不满足 $a$ ) 中的条件。

## 解答

**(a)** $\mathcal U\cap\mathcal U'$ 的滤子基可取 $V\cup V'$，因为任一共同邻近集可作为两个代表使用。若它是一致结构，针对 $V\cup V'$ 选共同的 $H$ 满足 $H^2\subseteq V\cup V'$，令 $W=W'=H$ 即必要性。

反向只需检查基元素中 $V,V'$ 对称的情形。由条件选 $W,W'$，可缩成对称的，且再缩使 $W^2\subseteq V$、$(W')^2\subseteq V'$。又 $WW'\subseteq V\cup V'$，取逆得 $W'W\subseteq V\cup V'$。因此共同邻近集 $W\cup W'$ 的平方包含于 $V\cup V'$。滤子本已含对角线，且取逆保持，故满足一致结构公理。

**(b)** 取 $X=\{a,b,c\}$，分别用划分 $\{\{a,b\},\{c\}\}$、$\{\{a\},\{b,c\}\}$ 的等价关系 $V,V'$ 定义两个主滤子。$VV'$ 含 $(a,c)$，但 $V\cup V'$ 不含。任何 $W,W'$ 分别包含 $V,V'$，所以条件失败。

---
