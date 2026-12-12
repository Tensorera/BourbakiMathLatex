## 题面

在线性有序集 I 中，我们称非空子集 J 为 I 的一个截段，如果每当 $\alpha$ 与 $\beta$ 是 J 的使 $\alpha < \beta$ 的元素时，有 $[\alpha, \beta] \subset J$。

a) 设 $(x_{i})_{i\in J}$ 是完备群 G 中的可乘族。试证：对每个截段 $J$（$I$ 的），族 $(x_{i})_{i\in J}$ 是可乘的（先考虑特殊情形：$J$ 的不属于 $J$ 的下界组成的集为空）。

b) 分划 $(\mathrm{J}_{\lambda})_{\lambda \in \mathbf{L}}$（$\mathbf{I}$ 的）称为有序分划，如果 $\mathbf{L}$ 是线性有序集，且关系 $\lambda < \mu, \alpha \in \mathrm{J}_{\lambda}, \beta \in \mathrm{J}_{\mu}$ 蕴含 $\alpha < \beta$；诸 $\mathrm{J}_{\lambda}$ 于是都是 $\mathbf{I}$ 的截段。若 $(x_{t})_{t \in \mathbf{I}}$ 是完备群 $\mathbf{G}$ 中的可乘族，试证：若令 $p_{\lambda} = \prod_{t \in J_{\lambda}} x_{t}$，则族 $(\mathrm{P}_{\lambda})_{\lambda \in \mathbf{L}}$ 是可乘的，且与族 $(x_{t})_{t \in \mathbf{I}}$ 有相同的积。c) 反之，若 $(\mathrm{J}_{\lambda})_{\lambda \in \mathbf{L}}$ 是 $\mathbf{I}$ 的有限有序分划，且 $(x_{t})_{t \in \mathbf{I}}$ 使诸族 $(x_{t})_{t \in J_{\lambda}}$ 中的每一个都是可乘的，则族 $(x_{t})_{t \in \mathbf{I}}$ 是可乘的。

## 解答

**a)** 题面首句的全族指标应为 $I$。先设 $J$ 是初段。给定右围域，选全族积网的一个柯西起点 $F_0$，固定在 $I\setminus J$ 的部分 $B=F_0\setminus J$。对任意包含 $F_0\cap J$ 的有限 $H,K\subset J$，对应全族积是 $p_{H\cup B}=p_Hp_B$、$p_{K\cup B}=p_Kp_B$，其右差恰为 $p_Hp_K^{-1}$，故在所给围域内。由完备性，$J$ 的积网收敛。对终段同理，用左围域并固定左边部分。一般非空截段先把它与位于它之前的所有指标合成初段，再把它视作该初段的终段，连续两次应用即可。

**b)** 令 $p$ 为全族积。给定 $p$ 的任意邻域 $W$，取含 $p$ 且包含于 $W$ 的闭邻域 $C$。取有限 $F_0\subset I$ 使所有 $F\supset F_0$ 的 $p_F$ 皆在 $C$ 中。令 $L_0$ 为 $F_0$ 所遇到的有限块指标集。取任意有限 $L'\supset L_0$，对每个 $\lambda\in L'$ 令有限 $F_\lambda\subset J_\lambda$ 按包含递增且包含 $F_0\cap J_\lambda$。各块有积 $p_\lambda$，又有序分划给出
\[
p_{\bigcup_{\lambda\in L'}F_\lambda}=\prod_{\lambda\in L'}p_{F_\lambda}.
\]
左边皆在 $C$，右边在有限积连续性下趋于 $\prod_{\lambda\in L'}p_\lambda$，故该极限也在 $C\subset W$。这正说明块积族可乘且积为 $p$。

**c)** 若块数有限，有限部分积 $p_F$ 恰是各块有限部分积依块顺序的乘积。给定总积候选值 $\prod_\lambda p_\lambda$ 的邻域，有限乘法的连续性给每个 $p_\lambda$ 的邻域，使各处在这些邻域的有限乘积落在目标邻域。对每块选使其积网进入该邻域的有限起点，将这些起点合并即可控制任何更大的总有限指标集。故全族可乘。

---
