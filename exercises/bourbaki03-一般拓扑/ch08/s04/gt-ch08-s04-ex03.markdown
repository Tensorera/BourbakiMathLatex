## 题面

利用第一章 § 3 第 6 号的命题 10，证明实射影空间 $\mathbf{P}_{n}(\mathbf{R})$ 同胚于 $\mathbf{P}_{n}(\mathbf{C})$ 的由至少具有一组实齐次坐标的那些点组成的子空间。$[\mathbf{R}_{n+1}^{*}$ 看作嵌入在 $\mathbf{C}_{n+1}^{*}$ 中，设 A 是 $\mathbf{R}_{n+1}^{*}$ 中的一个闭集，关于 $\Delta_{n}(\mathbf{R})$ 是饱和的；设 B 是所有点 $\zeta x$ 所成的集，其中 $x \in A$ 且 $\zeta \in U$ ；证明 $\overline{\mathbf{B}}$ 关于 $\Delta_{n}(\mathbf{C})$ 是饱和的，且 A 是 $\overline{\mathbf{B}}$ 在 $\mathbf{R}_{n+1}^{*}$ 上的迹。]

## 解答

对题定闭饱和集 $A\subset\mathbf R_{n+1}^*$，置 $B=\{\zeta x:|\zeta|=1,\ x\in A\}$。若 $\zeta_\lambda x_\lambda\to z\ne0$，从紧圆群取子网使 $\zeta_\lambda\to\zeta$。于是 $x_\lambda\to\zeta^{-1}z$，该极限是非零实向量且属于 $A$。所以 $B$ 自身已闭。任意非零复数等于正实数乘单位复数，而 $A$ 对实非零数饱和，故 $B$ 对复非零数饱和。若 $\zeta x$ 又是实非零向量，则查看一个 $x$ 的非零坐标即知 $\zeta=\pm1$，所以 $B$ 的实迹恰为 $A$。

包含映射诱导连续单射 $\mathbf P_n(\mathbf R)\to\mathbf P_n(\mathbf C)$，同一复射影线上的两非零实向量只差一个实非零倍。其像就是有实齐次坐标的点。由上面的闭饱和延拓和商拓扑，任何实射影闭集都是复射影闭集在该像上的迹，故逆连续，得到所求同胚。

---
