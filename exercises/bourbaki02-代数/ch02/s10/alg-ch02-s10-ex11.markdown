## 题面

设 E 是域 K 上维数 $\geqslant1$ 的一个右向量空间，H 是 E 的一个超平面。E 的每个使 H 的每个元素都不变的自同态 u 在过渡到商时给出 1 维商空间 E/H 的一个自同态，因而它具有形式 $\dot{x}\mapsto\dot{x}\mu(\dot{x})$ ，其中 $\mu(\dot{x})\in\mathrm{K}$ 满足 $\mu(\dot{x}\lambda)=\lambda^{-1}\mu(\dot{x})\lambda$ （对 $\lambda\in K^{*}$ ）。若 E 的一个使 H 的元素都不变的自同构所对应的 E/H 的自同构是恒等映射，则称它为超平面 H 的平延；否则称为超平面 H 的伸缩。当 u 是一个伸缩时，元素 $\mu(\dot{x})$ （对 $\dot{x}\in E/H$ ）所成的集——它是乘法群 $K^{*}$ 中共轭元素的一个类——称为伸缩 u 的类。

(a) 证明对每个伸缩，存在一条且仅一条 H 的补线，它在该伸缩下不变。

(b) 设 $\phi$ 是 $\mathbf{E}$ 上满足 $\mathbf{H} = \overline{\phi}(0)$ 的一个线性形式；证明对每个平延 $u$ （超平面 $\mathbf{H}$ 的平延），存在唯一的向量 $a \in \mathbf{H}$ ，使得 $u(x) = x + a\phi(x)$ （对所有 $x \in \mathbf{E}$ ）。设 $\Gamma(\mathbf{E}, \mathbf{H})$ 是 $\mathbf{GL}(\mathbf{E})$ 的由使 $\mathbf{H}$ 的每个元素不变的自同构组成的子群；证明超平面 $\mathbf{H}$ 的平延组成一个正规交换子群 $\Theta(\mathbf{E}, \mathbf{H})$ （ $\Gamma(\mathbf{E}, \mathbf{H})$ 的子群），它同构于加法群 $\mathbf{H}$ ；商群 $\Gamma(\mathbf{E}, \mathbf{H}) / \Theta(\mathbf{E}, \mathbf{H})$ 同构于乘法群 $\mathbf{K}^*$ 。为使 $\Gamma(\mathbf{E}, \mathbf{H})$ 交换，必要且充分条件是下列两个条件之一成立：（ $\alpha$ ) $\mathbf{K}$ 是含两个元素的域；（ $\beta$ ) $\mathbf{K}$ 交换且 $\dim \mathbf{E} = 1$ 。

(c) 设 E 是有限维的；证明对每个平延 u，存在 E 的一组基，使得 u 在这组基下的矩阵的所有对角元素都等于 1，且至多还有一个别的元素 $\neq0$ 。

(d) 证明群 $\Theta(E, H)$ 在群 $\mathbf{GL}(E)$ 中的中心化子（I，§ 5，第 3 号）是复合 $Z(E)\,\Theta(E, H) = \Theta(E, H)Z(E)$ —— $\Theta(E, H)$ 与中心 $Z(E)$ （ $\mathbf{GL}(E)$ 的中心）的复合（参见 § 1，习题 26）。属于该中心化子且使至少一个元素 $\neq0$ （属于 $E$ ）不变的自同构只有群 $\Theta(E, H)$ 的平延。若 $K$ 至少有 3 个元素，则 $\Gamma(E, H)$ 在 $\mathbf{GL}(E)$ 中的中心化子等于 $Z(E)$ 。

(e) 证明 $\Theta(\mathbf{E},\mathbf{H})$ 和 $\Gamma(\mathbf{E},\mathbf{H})$ 在 $\mathbf{GL}(\mathbf{E})$ 中的正规化子（I，§ 5，第 3 号）两者都等于由使 H 不变的自同构组成的子群。

## 解答

选 $e\notin H$，写 $E=H\oplus eK$。固定 $H$ 上各点的自同构唯一形如 $u(e)=h+e\lambda$，其中 $h\in H$、$\lambda\in K^\ast$。商上的标量换代表后变为 $\mu^{-1}\lambda\mu$，故类定义良好。平延对应 $\lambda=1$，伸缩对应 $\lambda\ne1$。

**(a)** 与 $H$ 互补的每条直线唯一写为 $(e+k)K$，$k\in H$。它稳定当且仅当 $h+k=k\lambda$，也就是 $k=h(\lambda-1)^{-1}$，因而唯一。

**(b)** 令 $\phi$ 为题给形式，可归一选 $e$ 使 $\phi(e)=1$。若 $u$ 是平延，取 $a=u(e)-e\in H$，则逐分量得到 $u(x)=x+a\phi(x)$，且在 $e$ 上取值说明 $a$ 唯一。两个这样的映射复合对应 $a$ 之和，因为 $\phi$ 在 $H$ 上为零。到 $\operatorname{GL}(E/H)\simeq K^\ast$ 的商作用满射，核为平延群，故平延群交换且正规，商群如题。

若 $H=0$，$\Gamma\simeq K^\ast$ 交换当且仅当 $K$ 交换。若 $H\ne0$，用固定 $H$ 且送 $e$ 到 $e\lambda$ 的映射共轭 $x\mapsto x+a\phi(x)$，得到参数 $a\lambda^{-1}$。只要 $\lambda\ne1$、$a\ne0$，这个参数便不同于 $a$，故此时 $\Gamma$ 不交换。若 $K=\mathbb F_2$，没有非平凡商标量，$\Gamma=\Theta$ 交换。

**(c)** 恒等映射任取基。否则在 $H$ 的一组基中包含非零 $a$，再添上 $e$。只有 $e$ 的像不同于原基元，且只多出一个基元 $a$，故矩阵有题设形式。

**(d)** 先设 $H\ne0$。平延群的公共不动向量恰为 $H$，故中心化它的 $g$ 保持 $H$。写 $g(e)=b+ec$。比较 $g$ 与任意平延在 $e$ 上的两种复合，得 $g(a)=ac$ 对所有 $a\in H$ 成立。$g$ 的右线性和 $H\ne0$ 迫使 $c$ 为中心标量。于是 $g$ 是中心位似和一个平延的积。反过来，中心位似与平延群中的元素确实都中心化它。若 $c\ne1$，比较不动向量 $h+et$ 的 $e$ 坐标得 $t=0$，再比较 $H$ 坐标得 $h=0$。所以有非零不动向量时只能是平延。

若 $|K|\ge3$，中心化 $\Gamma$ 的元素还须与某个 $e\mapsto e\lambda$（$\lambda\ne1$）交换。由 (b) 的共轭式，它的平延因子必须为恒等，故中心化子为中心。若 $H=0$，$\Theta$ 平凡，中心化子实际为整个 $\operatorname{GL}(E)$，这与题给首式只在 $K$ 交换时一致。此时固定一个非零向量的只能是恒等，且 $\Gamma=\operatorname{GL}(E)$ 的中心化子仍是中心。

**(e)** 若 $H\ne0$，两个子群的公共不动向量都恰为 $H$，因为二者都包含平延群且固定 $H$ 上所有向量。正规化它们的元素必须保持 $H$。反之，保持 $H$ 的自同构共轭后仍得到逐点固定 $H$ 的映射，且保持在商上为恒等这一性质，故正规化两群。$H=0$ 时两个正规化子都是整个线性群，结论也成立。

---
