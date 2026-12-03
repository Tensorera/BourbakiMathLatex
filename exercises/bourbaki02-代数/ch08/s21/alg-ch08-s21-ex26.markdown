## 题面

¶ 设 q 是一个素数的幂，F 是有 q 个元素的有限域；取 G 为群 $\mathbf{GL}(2, \mathbf{F})$。

a) 描述 G 的共轭类（区分四种类型的类，它们分别含有 1、$q^{2}-1$、$q^{2}+q$ 与 $q^{2}-q$ 个元素）。

b) 群 G 作用在 F 上的射影直线 P 上；考虑 G 的表示 $\pi_{P}$（习题 6）。对任意群同态 $\lambda : F^{*} \to K^{*}$，用 $\delta_{\lambda}$ 表示与同态 $\lambda \circ det$（从 G 到 $K^{*}$ 的同态）相伴的次数为 1 的表示，并令 $\pi_{\lambda} = \pi_{P} \otimes \delta_{\lambda}$。证明 $\pi_{\lambda}$ 不可约，并计算它的特征标。

c) 设 B 是由上三角矩阵组成的 G 的子群。对 $\lambda,\mu$（$\mathrm{Hom}(\mathrm{F}^{*},\mathrm{K}^{*})$ 中的元素），用 $\beta_{\lambda,\mu}$ 表示由 $\beta_{\lambda,\mu}((a_{ij}))=\lambda(a_{11})\mu(a_{22})$ 定义的 B 的次数为 1 的表示，并令 $\pi_{\lambda,\mu}=\mathrm{Ind}_{\mathrm{B}}^{\mathrm{G}}(\beta_{\lambda,\mu})$。证明 $\pi_{\lambda,\mu}$ 当 $\lambda\neq\mu$ 时不可约，而 $\pi_{\lambda,\lambda}$ 同构于 $\pi_{P}\oplus\delta_{\lambda}$（应用习题 8）。表示 $\pi_{\lambda,\mu}$ 与 $\pi_{\lambda',\mu'}$ 同构，当且仅当子集 $\{\lambda,\mu\}$ 与 $\{\lambda',\mu'\}$（$\mathrm{Hom}(\mathrm{F}^{*},\mathrm{K}^{*})$ 的子集）相等。

$d$ ) 设 $\mathrm{F}^{\prime}$ 是 F 的一个次数为 2 的扩张；取定 $\mathrm{F}'$ 在 F 上的一组基，就可把 $\mathrm{F}^{\prime *}$ 与 $\mathrm{G} = \mathrm{Aut}_{\mathrm{F}}(\mathrm{F}')$ 的一个子群等同起来。设 $\varphi \in \mathrm{Hom}(\mathrm{F}^{\prime *},\mathrm{K}^{*})$；计算 $\mathrm{Ind}_{\mathrm{F}^{\prime *}}^{\mathrm{G}}(\varphi)$，并证明它等于 $\mathrm{Ind}_{\mathrm{F}^{\prime *}}^{\mathrm{G}}(\varphi^q)$。用 $\lambda$ 表示 $\varphi$ 在 $\mathrm{F}^*$ 上的限制，并令 $\chi_{\varphi} = \chi_{\pi_{\mathrm{P}}\otimes \pi_{\lambda ,1}} - \chi_{\pi_{\lambda ,1}} - \mathrm{Ind}_{\mathrm{F}^{\prime *}}^{\mathrm{G}}(\varphi)$。证明：若 $\varphi \neq \varphi^q$，则我们有 $\langle \chi_{\varphi},\chi_{\varphi}\rangle = 1$ 与 $\chi_{\varphi}(1) = q - 1$，从而 $\chi_{\varphi}$ 是一个不可约表示 $\pi_{\varphi}$（维数为 $q - 1$ 的表示）的特征标。证明用这种方法我们得到 $\frac{1}{2} q(q - 1)$ 个两两不同构的不可约表示。

e) 证明诸不可约表示 $\pi_{\lambda}$（$\lambda\in\mathrm{Hom}(\mathrm{F}^{*},\mathrm{K}^{*})$）、$\pi_{\lambda,\mu}$（$\{\lambda,\mu\}$ 是 $\mathrm{Hom}(\mathrm{F}^{*},\mathrm{K}^{*})$ 的一个二元素子集）与 $\pi_{\varphi}$（$\varphi\in\mathrm{Hom}(\mathrm{F}^{\prime*},\mathrm{K}^{*})$ 且 $\varphi\neq\varphi^{q}$）两两不同构，并且 G 的每个不可约表示都同构于它们之一。

## 解答

用 $T=F'^\times$ 表示非分裂环面，$\pi_P$ 取习题 6(d) 的坐标和零表示，记为 $\mathrm{St}$。下列内积作为整数重数用普通特征标计算；非模正特征用正文特征标基变换定理得到同样的不可约类型。

a) 有四类 Jordan 形式，分别为标量 $aI$、单个 Jordan 块 $J(a)$（$a\in F^\times$）、异根对角 $\operatorname{diag}(a,b)$（无序且 $a\ne b$）、乘法算子 $m_z$（$z\in F'^\times\setminus F^\times$，按 $\{z,z^q\}$）。相应中心化子阶为 $|G|,q(q-1),(q-1)^2,q^2-1$。这是因为后三区的中心化子分别是 $aI+bN$ 的可逆元、对角可逆元、$F'$ 乘法的可逆元。除以它们得类基数 $1,q^2-1,q(q+1),q(q-1)$。

b) 射影直线上作用双传递，故 $\mathrm{St}$ 不可约。四类元素的固定直线数分别为 $q+1,1,2,0$，故 $\chi_{\mathrm{St}}$ 为 $q,0,1,-1$。乘以 $\lambda(\det g)$ 得 $\chi_{\pi_\lambda}$，扭转保持不可约。

c) $B$ 是一点的稳定子，在射影直线上恰有两个轨道，故只有两个双陪集；第二个的交子群是对角环面，共轭对换两个因子。习题 8 及互反使 $\dim\operatorname{Hom}_G(\pi_{\lambda,\mu},\pi_{\lambda',\mu'})$ 是有序对完全相等和交叉相等这两个指示数之和。因而不同元时不可约，且同构恰为无序对相同。相等元时 $\beta_{\lambda,\lambda}$ 是 $\delta_\lambda|_B$，所以 $\pi_{\lambda,\lambda}\simeq(K\oplus\mathrm{St})\otimes\delta_\lambda=\delta_\lambda\oplus\pi_\lambda$；题面直和的 $\pi_P$ 漏了扭转。

d) 习题 20 在 $T$ 上的诱导公式给四类值，依次是 $q(q-1)\varphi(a),0,0,\varphi(z)+\varphi(z^q)$，当然在 Frobenius 扭转下不变。$\pi_{\lambda,1}$ 的标量值为 $(q+1)\lambda(a)$，Jordan 值为 $\lambda(a)$，非分裂类值为零；这可按各固定直线上的一维纤维求迹。故题定义的虚特征标四类值为
$$
(q-1)\lambda(a),\quad -\lambda(a),\quad 0,\quad
-(\varphi(z)+\varphi(z^q)).
$$
当 $\varphi\ne\varphi^q$，在整个 $T$ 上两特征正交，所以这两个特征之和的绝对值平方和为 $2(q^2-1)$，其中标量部分贡献 $4(q-1)$。除去标量并按二元轨道分组，平方和为 $(q-1)^2$。乘类基数求范数，其分子为
$$
(q-1)^3+(q-1)(q^2-1)+q(q-1)(q-1)^2=|G|.
$$
故范数为 $1$，而在 $1$ 的正值为 $q-1$，所以是不可约特征标。相同的虚特征标在标量上给相同限制，在非分裂类上给相同的两特征和，合起来在 $T$ 上全等，故由线性无关性两特征属同一 Frobenius 轨道。$T$ 的 $q^2-1$ 个特征中 $q-1$ 个被固定，其余二元轨道数为 $q(q-1)/2$。

e) 穷尽列表需加上 $\delta_\lambda$ 的 $q-1$ 个一维类型，题面遗漏了它们。$\pi_\lambda$ 彼此不同，因为非分裂类上值为负的 $\lambda(N_{F'/F}z)$，而每个范数值的纤维大小 $q+1$，其中至多两个标量。其余类型的次数为 $q+1,q-1,1$，一般可按次数区分；$q=2$ 时 $q-1=1$，此时该额外的一维类型和 $\delta_1$ 在 Jordan 类上的值为 $-1,1$，故仍不同。加上 c)、d) 的互异性，总数为
$$
2(q-1)+(q-1)(q-2)/2+q(q-1)/2=q^2-1.
$$
这正是 a) 的类数，且在分裂半单群代数中类数等于不可约类型数，所以列表穷尽。

---
