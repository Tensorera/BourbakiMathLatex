## 题面

**第 12 题** ¶

考虑实或复完备可赋范空间 E, 以及 E 的一个闭向量子空间 F, 满足 $F^{0}$ 在 $E^{\prime}\dagger$ 中没有拓扑补空间 (a) 令 A (分别为 B) 为 E (分别为 F) 的连续自同态所成的完备可赋范空间. 令 C 为满足  的 $u \in A$ 的集合. 令 $u(F) \subset F$$\alpha$ 为从 C 到  的映射 $u \mapsto (u, u \mid F)$. 则 $A \times B$$\alpha$ 是从完备可赋范空间 C 到 $A \times B$ 的一个闭向量子空间上的同构, 且 $\alpha(C)$ 在 $A \times B$ 中没有拓扑补空间. (令 $x \in E$ 满足 $x \notin F$. 令 $\xi \in \mathrm{F}^0$ 满足 $\langle x, \xi \rangle = 1$. 若 $\eta \in \mathrm{E}'$, 令 $\tilde{\eta}$ 表示 A 中的元素 $y \mapsto \langle y, \eta \rangle x$. 假设存在从 A × B 到  的投影算子 $\pi$. 定义 $\alpha(\mathrm{C})$$\tilde{\pi} \colon \mathrm{E}' \to \mathrm{E}'$ 为 $\tilde{\pi}(\eta) = t(\alpha^{-1}(\pi(\tilde{\eta}, 0)))(\xi)$. 则 $\tilde{\pi}$ 是从 $\mathrm{E}'$ 到 $\mathrm{F}^0$ 的投影算子, 矛盾.)

如下: $M = \bigoplus_{i=0}^{n} M_{i}$ 按 $M_{i}$ 分次; $M_{0}$ 是 1 的标量倍数的集合; $M_{i}$ 是非零元素 u 的标量倍数的集合; $M_{2} = \{0\}$; $M_{3} = F$; $M_{4} = E$; 当 i $M_{i} = \{0\}$> 5 时 ; 对所有 $x \in M_{3}$ 有 ux = x. 令 N 为完备可赋范空间 M 的连续自同态所成的完备可赋范空间. 令 $N_{1}$ 为 M 的连续导子的集合. 利用 (a) 证明 $N_{1}$ 在 N 中没有拓扑补空间.

**(c)** 证明 M 的双连续自同构群是 $\mathbf{GL}(\mathbf{M})$ 的李拟子群, 但不是 $\mathbf{GL}(\mathbf{M})$ 的李子群. (使用命题 18 的推论 2 以及 (b).)

## 解答

**(a)** $C=\{u\in A:u(F)\subset F\}$ 为闭线性子空间，限制映射 $C\to B$ 连续，所以 $\alpha(C)$ 为闭图，且由第一坐标看出 $\alpha$ 有连续逆。若 $P:A\times B\to\alpha(C)$ 是连续线性投影，选 $x\notin F$，由 Hahn–Banach 取 $\xi\in F^0$ 且 $\xi(x)=1$。定义
$$
Q(\eta)=\big(\alpha^{-1}P(\tilde\eta,0)\big)^*\xi,\qquad
\tilde\eta(y)=\eta(y)x .
$$
这个连续线性映射取值于 $F^0$，因为 $\alpha^{-1}P(\tilde\eta,0)$ 保持 $F$。若 $\eta\in F^0$，则 $\tilde\eta(F)=0$，故 $(\tilde\eta,0)\in\alpha(C)$，从而 $Q(\eta)=\tilde\eta^*\xi=\eta$。这是矛盾的投影。

**(b)** 缺失的小标题下的代数可明确为：$M_0=K1,M_1=Ku,M_2=0,M_3=F,M_4=E$，更高分量为零；除单位乘法外，正次数中唯一指定的非零乘积是 $u x=x$（$x\in F$，右端用包含映到 $E$；取交换版本时也令 $xu=x$）。这些规则给出有界结合乘法，因为任何三个正次数因子的乘积均为零。将 $A\times B$ 连续线性嵌入 $N$，令 $(a,b)$ 分别作用在 $M_4,M_3$，在其他分量为零。若 $(a,b)\in\alpha(C)$，该算子保持次数并为导子：只需检查 $u x=x$ 的 Leibniz 恒等式，它正是 $a|_F=b$。

反设 $P_1:N\to N_1$ 是连续线性投影。任何导子的次数零分量（对各 $M_i$ 只取到同一分量的块）仍为导子，因为乘法保持次数。对这一次数零导子 $D$，记 $D(u)=\lambda u$、$D|_F=b$、$D|_E=a$。Leibniz 公式给出 $a(x)=\lambda x+b(x)$ 对 $x\in F$ 成立，所以 $(a,b+\lambda\,1_F)\in\alpha(C)$。把这个提取映射与 $P_1$ 及上述嵌入复合，就得到从 $A\times B$ 到 $\alpha(C)$ 的连续投影，因为在 $\alpha(C)$ 上嵌入本来是 $\lambda=0$ 的导子。与 (a) 矛盾。

**(c)** 代数自同构群是保持单位及乘法张量的线性稳定子。命题 18 推论 2 给出它是 $\mathrm{GL}(M)$ 的李拟子群，李代数恰为连续导子（这也由将保持乘法的恒等式微分得到）。若它是李子群，则切空间在 $N=L(\mathrm{GL}(M))$ 中有拓扑补空间，违反 (b)。故不是李子群。

---
