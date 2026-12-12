## 题面

**第 6 题** ¶

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

假设 g 是绝对单的，并以 h 表示其 Coxeter 数。令 x 为 g 的幂零元素。证明 $(\operatorname{ad} x)^{2h-1} = 0$，且 $(\operatorname{ad} x)^{2h-2} \neq 0$ 当且仅当 x 是主的。（化归到 g 分裂且 x 含于命题10的子代数 $n_{+}$ 中的情形。重复命题10的证明。）

## 解答

扩到代数闭包，并取包含 $x$ 的 Borel 子代数；幂零元在其中的正根部分 $\mathfrak n_+$ 里。令 $m=h-1$ 为最高根 $\gamma$ 的高度，按根高给 $\mathfrak g$ 分次（Cartan 部分高度零）。分次只在 $-m,\ldots,m$ 范围，而 $\operatorname{ad}x$ 每次至少提高一，故 $(\operatorname{ad}x)^{2m+1}=0$。

若 $(\operatorname{ad}x)^{2m}\ne0$，唯一可能的非零作用是从最低根空间 $\mathfrak g^{-\gamma}$ 到最高根空间 $\mathfrak g^\gamma$，并且每一步都恰好提高一。因此只会用到 $x$ 的简单根分量。若其中某根 $\alpha$ 的分量缺失，运算不能从 $-\gamma$ 到 $\gamma$，因为 $2\gamma$ 在该简单根基中的 $\alpha$ 系数正。因此所有简单根分量非零，按命题 10 即为主。

反过来，主幂零元经代数闭包上的初等共轭可取标准主三元组的 $x_0$。该三元组的 $h_0$ 在简单根上值 $2$，故其最高权 $2m$ 由 $\mathfrak g^\gamma\ne0$ 实现。相应的 $\mathfrak{sl}_2$ 单模上，升算子从最低权到最高权的 $2m$ 次幂非零，故 $(\operatorname{ad}x_0)^{2m}\ne0$。各个幂是否为零以及主性的中心化子维数条件都可沿扩域下降，得到所求。

---
