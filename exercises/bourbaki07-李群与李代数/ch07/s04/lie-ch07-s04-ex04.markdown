## 题面

**第 4 题**

假定所有李代数及其上的模均在 $k$ 上有限维；从 §3 起，假定 $k$ 的特征为零。

记号与假定同 §4 第 1、2、3 节。

假设 $k = \mathbf{C}$ 且 $\mathbf{G}$ 连通。证明下列性质等价：

**(i)** G 幂零。

**(ii)** 每个 $\neq 1$ 的 $G$ 中元素都正则。

（先证明 (ii) 蕴涵

**(ii)** $^{\prime}$ g 的每个 $\neq 0$ 的元素都正则。

再注意，若 $g \neq 0$ ，则 g 含有元素 $x \neq 0$ 使 ad x 幂零，参见 §3 习题 10。推出 g 幂零，从而得 (i)。

## 解答

若 $G$ 连通且幂零，则其李代数幂零。由 Engel 定理，所有 $\operatorname{ad}x$ 关于同一旗严格三角，因而所有 $\operatorname{Ad}(\exp x)$ 关于此旗都是单位三角的。连通群由单位元附近的指数像生成，所以每个 $\operatorname{Ad}(g)$ 都幺幂，$r_{\operatorname{Ad}}$ 恒为 $\dim\mathfrak g$，每个群元素正则。

反过来，设每个非单位群元素正则。在 $0$ 附近指数是局部同构，且可取邻域使 $\operatorname{ad}x$ 的全部谱落在一个其中 $e^z=1$ 仅当 $z=0$ 的小圆盘内。因此
$$
r_{\operatorname{Ad}}(\exp x)=\dim\mathfrak g^0(x).
$$
这在单位元附近的局部下极限为 $\operatorname{rk}\mathfrak g$，因为李代数正则元稠密，而 $r_{\operatorname{Ad}}^0$ 局部恒定。对于任意 $0\ne x\in\mathfrak g$，选充分小 $t\ne0$，$\exp(tx)\ne1$，且它正则，故 $\dim\mathfrak g^0(x)=\dim\mathfrak g^0(tx)=\operatorname{rk}\mathfrak g$。于是每个非零李代数元素正则。

若 $\mathfrak g\ne0$，§3 第 10 题保证有非零 $x$ 的 $\operatorname{ad}x$ 幂零。这个 $x$ 的广义零空间是全体，故秩等于维数，再由 Engel 定理得 $\mathfrak g$ 幂零。零李代数时也一样。连通李群的幂零性等价于其李代数的幂零性（第三章 §9），故 $G$ 幂零。

---
