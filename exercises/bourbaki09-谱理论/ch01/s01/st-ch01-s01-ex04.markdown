## 题面

设 A 为 C 上的交换代数，I 为 A 的理想，h 为 I 到 A 中的典范单射，S 为在 I 上为零的 $\chi \in \mathsf{X}'(\mathsf{A})$ 所成的集合。

**a)** $X'(h)$ 是满射的。

**b)** $\mathsf{X}^{\prime}(h)|(\mathsf{X}^{\prime}(\mathsf{A})-\mathsf{S})$ 是从 $\mathsf{X}^{\prime}(\mathsf{A})-\mathsf{S}$ 到 $\mathsf{X}(\mathsf{I})$ 上的同胚。（设 $\chi_{0}\in\mathsf{X}^{\prime}(\mathsf{A})-\mathsf{S}$ 。设 $x_{1},\ldots,x_{n}\in\mathsf{A}$ ，$\varepsilon>0$ ，并设 V 为 $\chi_{0}$ 在 $\mathsf{X}^{\prime}(\mathsf{A})$ 中由 $|(\chi-\chi_{0})(x_{i})|\leqslant\varepsilon,(i=1,\ldots,n)$ 所定义的邻域。设 $u_{0}\in I$ 满足 $\chi_0(u_0) = 1$ 。我们有 $u_i = u_0x_i \in I$ 。于是，若 $|(\chi - \chi_0)(u_i)| \leqslant \delta$ （ $i = 0, 1, \ldots, n$ ），其中 $\delta$ 足够小，则我们有 $\chi \in V$ 。）

## 解答

记 $X'(A)$ 包含零同态。若 $\psi$ 为 $I$ 上的非零特征，取 $u\in I$ 使 $\psi(u)=1$，并设 $\chi(a)=\psi(au)$。$\chi|_I=\psi$，且 $\psi(au)\psi(bu)=\psi(ab u^2)=\psi(abu)$，故 $\chi$ 为特征。任一延拓因 $\chi(u)=1$ 必有该式，所以唯一；零特征显然也可延拓，得 a)。

限制映射对逐点收敛拓扑连续，并在所述非零部分双射。给定 $\psi_0$，选 $u$ 使 $\psi_0(u)=1$。在 $\psi(u)\ne0$ 的邻域中，延拓的各点值为 $\chi(a)=\psi(au)/\psi(u)$，是连续商，故逆连续。这证明 b)。

---
