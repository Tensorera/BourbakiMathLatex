## 题面

设 A 为主理想整环，设 $\pi$ 为 A 的一个不可约元素，并设 M 为 A 上的 $\pi$ -准素模。设 I 为满足如下条件的序数 $\alpha$ （集合论，III，第 225 页，习题14）组成的集：序数之集 $< \alpha$ 的基数至多等于 M 的基数。由超限归纳法，定义 M 的子模 $\mathbf{M}^{(\alpha)}$ ——对所有 $\alpha \in I$ ——如下：取 $\mathbf{M}^{(0)} = \mathbf{M}$ ；取 $\mathbf{M}^{(\alpha + 1)} = \pi \mathbf{M}^{(\alpha)}$ ；并且如果 $\alpha$ 是极限序数，取 $\mathbf{M}^{(\alpha)}$ 为所有 $\mathbf{M}^{(\beta)}$ （给定 $\beta < \alpha$ ）的交集。

a) 证明存在一个最小序数 $\tau \in I$ 使得 $M^{(\tau + 1)} = M^{(\tau)}$ （M 的末端序数）。证明 $M^{(\tau)}$ 在 M 中有补，并且是若干同构于 $U_{\pi}$ 的子模的直和（习题 3）。称 M 是约化的，如果 $M^{(\tau)} = 0$ 。

b) 设 M 为约化 $\pi$ -模。对所有 $x \in \mathbf{M}$ ，证明存在一个最大序数 $\gamma(x) \leqslant \tau$ 使得 $x \in \mathbf{M}^{(\gamma(x))}$ （特别地， $\gamma(0) = \tau$ ）。推广习题 8 中的定义，我们称 $\gamma(x)$ 为 $x$ 在 M 中的高度。证明若 $\gamma(x) < \gamma(y)$ ，则 $\gamma(x + y) = \gamma(x)$ ，且若 $\gamma(x) = \gamma(y)$ ，则 $\gamma(x + y) \geqslant \gamma(x)$ 。我们称 $x$ 关于 M 的子模 N 是适当的，如果对所有 $y \in \mathbf{N}$ ，高度 $\gamma(x + y)$ 至多等于 $\gamma(x)$ ；证明此时 $\gamma(x + y) = \inf(\gamma(x), \gamma(y))$ 对所有 $y \in \mathbf{N}$ 成立。

c) 设 $\alpha < \tau$ 为一个序数，并设 $\tilde{\mathbf{M}}^{(\alpha)}$ 为 $\mathbf{M}^{(\alpha)}$ 的子模，由那些 $x$ （使得 $\pi x = \pi y$ 对某个 $y \in \mathbf{M}^{(\alpha + 1)}$ ）组成。对于那些具有此性质的 $y \in \mathbf{M}^{(\alpha + 1)}$ ，形如 $u = x - y$ 的元素构成 模 $\mathbf{M}(\pi) \cap \mathbf{M}^{(\alpha + 1)}$ 在 $\mathbf{M}(\pi) \cap \mathbf{M}^{(\alpha)}$ 中的一个类；如果 $\varphi$ 是从 $\mathbf{M}(\pi) \cap \mathbf{M}^{(\alpha)}$ 到该模关于 $\mathbf{M}(\pi) \cap \mathbf{M}^{(\alpha + 1)}$ 的商上的典范同态，则证明映射 $\psi$ ——它将 $x$ 映为 $\varphi(u)$ ——是一个核为 $\mathbf{M}^{(\alpha + 1)}$ 的同态，并且因此 $\tilde{\mathbf{M}}^{(\alpha)} / \mathbf{M}^{(\alpha + 1)}$ 同构于 $(\mathbf{M}(\pi) \cap \mathbf{M}^{(\alpha)}) / (\mathbf{M}(\pi) \cap \mathbf{M}^{(\alpha + 1)})$ 。

d) 设 N 是 M 的一个子模，并设 $x \in \tilde{\mathbf{M}}^{(\alpha)}$ 是高度为 $\alpha$ 的元素；证明 x 关于 N 是适当的，当且仅当 $\mathbf{M}(\pi) \cap \mathbf{M}^{(\alpha)}$ 中对应的元素 u = x - y （参见 c)）关于 N 是适当的。存在这样的元素 x，当且仅当 $\mathbf{N} \cap \tilde{\mathbf{M}}^{(\alpha)}$ 在同态 $\psi$ 下的像不同于 $(\mathbf{M}(\pi) \cap \mathbf{M}^{(\alpha)}) / (\mathbf{M}(\pi) \cap \mathbf{M}^{(\alpha + 1)})$ 。

## 解答

a) 若直到基数为 $|M|$ 的下一初始序数为止，每个后继步都严格下降，选 $x_\alpha\in M^{(\alpha)}\setminus M^{(\alpha+1)}$ 将得到超过 $|M|$ 个不同的元素。故此前必有首次相等；一旦相等，以后各层也相等。有限模则在有限多个下降步后稳定。稳定层满足 $\pi M^{(\tau)}=M^{(\tau)}$，故可除并内射，分裂且由习题 3 分类为若干 $U_\pi$ 的直和。

b) 若 $x\ne0$，它首次不属于某层的序数存在（因为 $M^{(\tau)}=0$），而按极限步的交定义，首次缺失必是后继 $\alpha+1$；取高度 $\alpha$。零的高度按要求取 $\tau$。两元素若高度不同，较高者在较低者的下一层，因此和的高度等于较低者；高度相同则和至少仍在该层。若 $x$ 关于 $N$ 适当，后者与适当性的上界结合便得到所求最小值公式。

c) 简记 $M_\alpha=M^{(\alpha)}$，$S=M[\pi]$。定义给出 $\widetilde M_\alpha=(S\cap M_\alpha)+M_{\alpha+1}$，因为 $x$ 和相应的 $y$ 之差被 $\pi$ 消去。将该和中的分量 $u$ 投影到 $(S\cap M_\alpha)/(S\cap M_{\alpha+1})$，差异恰落在分母中，得到满射及所述核。

d) 加上 $M_{\alpha+1}$ 的元素不改变一个 $M_\alpha$ 中元素是否能经某个 $N$ 中元素平移到 $M_{\alpha+1}$。这证明 $x,u$ 的适当性等价。进一步，$x$ 不适当，或其高度本已大于 $\alpha$，恰当 $x\in (N\cap\widetilde M_\alpha)+M_{\alpha+1}$。由 c) 的商同构，适当的高度 $\alpha$ 元素存在恰当所述像为真子空间。

---
