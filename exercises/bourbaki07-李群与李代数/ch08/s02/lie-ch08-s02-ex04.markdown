## 题面

**第 4 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

设 $(\mathfrak{g},\mathfrak{h})$ 是一个分裂半单李代数，且 $(X_{\alpha})_{\alpha \in \mathrm{R}}$ 是满足引理 2 条件的元素族。如果 $\alpha ,\beta \in \mathrm{R}$ 且 $\alpha +\beta \in \mathrm{R}$，则定义 $\mathrm{N}_{\alpha \beta}$，使其满足公式 $[X_{\alpha},X_{\beta}] = \mathrm{N}_{\alpha \beta}X_{\alpha +\beta}$；如果 $\alpha +\beta \notin \mathrm{R}$，则置 $\mathrm{N}_{\alpha \beta} = 0$。证明下列公式：

$a)\mathrm{N}_{\alpha \beta} = -\mathrm{N}_{\beta \alpha}.$

**b)** 如果 $\alpha, \beta, \gamma \in \mathbb{R}$ 满足 $\alpha + \beta + \gamma = 0$，则

$$
\frac {\mathrm{N} _ {\alpha \beta}}{\langle \gamma , \gamma \rangle} = \frac {\mathrm{N} _ {\beta \gamma}}{\langle \alpha , \alpha \rangle} = \frac {\mathrm{N} _ {\gamma \alpha}}{\langle \beta , \beta \rangle}.
$$

**c)** 如果 $\alpha, \beta, \gamma, \delta \in \mathbb{R}$ 满足 $\alpha + \beta + \gamma + \delta = 0$，且没有一对元素的和为零，则有：

$$
\frac {\mathrm{N} _ {\alpha \beta} \mathrm{N} _ {\gamma \delta}}{\langle \gamma + \delta , \gamma + \delta \rangle} + \frac {\mathrm{N} _ {\beta \gamma} \mathrm{N} _ {\alpha \delta}}{\langle \alpha + \delta , \alpha + \delta \rangle} + \frac {\mathrm{N} _ {\gamma \alpha} \mathrm{N} _ {\beta \delta}}{\langle \beta + \delta , \beta + \delta \rangle} = 0.
$$

## 解答

按此节约定，$[X_\alpha,X_{-\alpha}]=-H_\alpha$。在任一题定非退化不变型下，根与负根的配对是
$$
\langle X_\eta,X_{-\eta}\rangle
=-\tfrac12\langle H_\eta,H_\eta\rangle
=-\frac{2}{\langle\eta,\eta\rangle},
$$
其中根上的型是 Cartan 上配对的逆型。

**a)** 括号反对称直接给出。

**b)** 三根之和为零时，$\langle[X_\alpha,X_\beta],X_\gamma\rangle$ 在循环置换下不变（双线性型不变性）。把每次括号写成根系数，并代入上述配对，得到三个比值相等。

**c)** 将 Jacobi 恒等式 $[[X_\alpha,X_\beta],X_\gamma]+[[X_\beta,X_\gamma],X_\alpha]+[[X_\gamma,X_\alpha],X_\beta]=0$ 与 $X_\delta$ 配对。用不变性，第一项变为 $\langle[X_\alpha,X_\beta],[X_\gamma,X_\delta]\rangle$，其余循环同理。各对根的和互为负，代入根向量配对并约去共同的 $-2$，恰得所列等式。若某个根和不是根，该整个加项定义为零，由对应括号为零得出；无需对可能为零的非根长度作除法。

---
