## 题面

设 T 是波兰局部紧空间，$\mu$ 是 T 上的有界正测度，R 是 T 中的 $\mu$ -可测等价关系。设 $\Omega$ 是 T 上测度空间 $\mathcal{M}(\mathrm{T})$ 中由满足 $\lambda \geqslant 0$ 、总质量 $\leqslant 1$ 且非零的测度组成的子集；$\Omega$ 赋有淡拓扑（第 III 章 §1，第 9 号，命题 15 的推论 2）时是局部紧的。证明存在唯一的正测度 $\rho$ （ $\Omega$ 上的），使得： $1^{\circ} \mu = \int_{\Omega} \lambda d\rho(\lambda)$ ； $2^{\circ} \rho$ 集中于一个子集 $B_{0}$ （ $\Omega$ 中由总质量为 1、由模 R 的类承载的测度组成的子集）上，且 $B_{0}$ 的两个不同元素由不同的类承载。（考虑分解 $b \mapsto \lambda_{b}$ （ $\mu$ 按关系 R 的一种分解），使所有 $\lambda_{b}$ 都具有总质量 1，并考虑 B 在映射 $b \mapsto \lambda_{b}$ （ B 到 $\Omega$ 中的）下的像；利用定理 4。）

## 解答

用可测等价关系的表示取 $p:T\to B$，并令 $\nu=p(\mu)$；$\mu$ 有限使这个像有定义。定理 1 给出规范化的分解 $\lambda_b$，几乎处处为由单一纤维承载的概率测度。其淡可测映射（在满测度处定义）将 $\nu$ 推到 $\Omega$ 上，所得 $\rho$ 满足 $1^\circ$。$\lambda_b$ 在分解的满测度集上按纤维互不相同，且可取一列使该映射连续的紧片覆盖至零集，故其像包含一个承载 $\rho$ 的可测集 $B_0$，满足 $2^\circ$。

反之，设 $\widetilde\rho$ 满足两条性质。由紧支集截断递增到 $1$，有 $\widetilde\rho(\Omega)=\mu(T)<\infty$。将 $p$ 改为在一个零 Borel 集 $N$ 外与它相同的 Borel 映射 $p_0$：在承载 $\mu$ 的可数个 Lusin 紧片上保留原值，其余取常值。重心公式由单调类推广到 Borel 测试，故 $\int\lambda(N)d\widetilde\rho=0$。几乎所有 $\lambda$ 为概率，且推前 $p_0(\lambda)$ 是某个 $\varepsilon_b$。其标签 $b=\pi(\lambda)$ 可测：对 Borel 变量的测度测试可测，推前可用可数连续测试确定，而 Dirac 映射在其像上有 Borel 逆。也可通过在概率测度空间取开集测试 $\pi^{-1}(U)=\{\lambda:\lambda(p_0^{-1}(U))=1\}$ 验证。对 $B_0$ 的满测度部分，$\pi$ 按单纤维条件单射。由 Lusin 性取承载 $\widetilde\rho$ 的可数紧片，其上 $\pi$ 连续；各片有连续逆，故逆在像上可测。重心公式表明 $\pi(\widetilde\rho)=\nu$。按该逆写 $\widetilde\rho$ 为 $\nu$ 的像，所得到的 $\lambda$ 族正是 $\mu$ 对 $p$ 的规范化分解。由定理 1 的唯一性（亦见定理 4），它几乎处处与原 $\lambda_b$ 相同，故 $\widetilde\rho=\rho$。

---
