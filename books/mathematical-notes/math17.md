---
title: "math17"
---

# $D^b(A\text{--}\mathrm{mod}) \simeq D^b(\mathrm{mod}\text{--}B)$

$A$: 体 $k$ 上の有限次元代数
$M$: 有限 $A$ 加群
$B \coloneqq \mathrm{End}_A(M)$
$M$ は $A \otimes_k B$ 加群

$$
\begin{aligned}
  F &\coloneqq \mathrm{Hom}_A(M, -): A\text{--}\mathrm{mod} \to \mathrm{mod}\text{--}B \\
  G &\coloneqq - \otimes_B M: \mathrm{mod}\text{--}B \to A\text{--}\mathrm{mod}
\end{aligned}
$$

$F, G$ によって、$\mathrm{add}M$ と $\mathcal{P}_B$ は圏同値

[Lem]
$\mathrm{proj. dim} M < \infty$ かつ $\mathrm{Ext}_A^i(M, M) = 0 \ (i > 0)$ かつ $M\text{--}\mathrm{codim}({}_AA) < \infty$ とする。$F, G$ によって $K^{-, b}(\mathrm{add}M)$ と $K^{-, b}(\mathcal{P}_B)$ は三角圏として同値

まず、$X \in K^{-, b}(\mathrm{add}M)$ とする。$H^i(X) = 0 \ (i < a)$ とする

$$
\cdots \to X^{a - 2} \to X^{a - 1} \to B_X^a \to 0
$$

は $B_X^a$ の $\mathrm{add}M$ による分解。$i < a$ に対して、$0 \to B_X^i \to X^i \to B_X^{i + 1} \to 0$ は完全だから、$\mathrm{Hom}_A(M, -)$ を適用すると、$\mathrm{Ext}^j(M, B_X^{i + 1}) \simeq \mathrm{Ext}^{j + 1}(M, B_X^i) \ (i < a, j \ge 1)$。$\mathrm{proj. dim} M < \infty$ だから、$\mathrm{Ext}_A^1(M, B_X^i) = 0 \ (i \le a)$。短完全列に分解して考えれば

$$
\cdots \to F(X^{a - 2}) \to F(X^{a - 1}) \to F(B_X^a) \to 0
$$

は完全だから、$F(X) \in K^{-, b}(\mathcal{P}_B)$。次に、$P \in K^{-, b}(\mathcal{P}_B)$ とする。$H^i(P) = 0 \ (i < a')$ とすると

$$
\cdots \to P^{a' - 1} \to P^{a'} \to P^{a'} / B_P^{a'} \to 0
$$

は $P^{a'} / B_P^{a'}$ の射影分解。$H^i(G(P)) = \mathrm{Tor}^B_{a' - i}(P^{a'} / B_P^{a'}, {}_BM) \ (i < a')$ だから $\mathrm{proj. dim} {}_BM \le M\text{--}\mathrm{codim}({}_AA) < \infty$ から $G(P) \in K^{-, b}(\mathrm{add}M)$ がわかる

[Lem]
$\mathrm{gl. dim} A < \infty$ かつ $\mathrm{Ext}^i(M, M) = 0 \ (i > 0)$ かつ $M\text{--}\mathrm{codim}({}_AA) < \infty$ とすると

$$
\mathrm{r. gl. dim} B < \infty
$$

単純右 $B$ 加群 $S$ に対して、$\mathrm{proj. dim} S < \infty$ を示せば良い。射影分解

$$
\cdots \to P^{-1} \to P^0 \to S \to 0
$$

を取る。$P \coloneqq (\cdots \to P^{-1} \to P^0 \to 0) \in K^{-, b}(\mathcal{P}_B)$ とする。$G(P) \in K^{-, b}(\mathrm{add}M)$ だから、$X \in K^b(\mathrm{add}M)$ が存在して、$K^-(\mathrm{add}M)$ 内で $G(P) \simeq X$。さらに $F$ で送れば、$K^-(\mathcal{P}_B)$ 内で $P \simeq F(X)$。$X^i = 0 \ (i < a)$ とすると、任意の右 $B$ 加群 $N$ に対して

$$
\mathrm{Ext}_B^i(S, N) \simeq H^i(\mathrm{Hom}_B^\cdot(P, N)) \simeq H^i(\mathrm{Hom}_B^\cdot(F(X), N))
$$

は $i > -a$ で消える

[Thm]
$\mathrm{gl. dim} A < \infty$ かつ $\mathrm{Ext}^i(M, M) = 0 \ (i > 0)$ かつ $M\text{--}\mathrm{codim}({}_AA) < \infty$ とすると

$$
D^b(A\text{--}\mathrm{mod}) \simeq D^b(\mathrm{mod}\text{--}B)
$$

$D^b(A\text{--}\mathrm{mod}) \simeq K^b(\mathrm{add}M) \simeq K^b(\mathcal{P}_B) \simeq D^b(\mathrm{mod}\text{--}B)$

[Lem]
上の射は $\mathbf{R}\mathrm{Hom}_A(M, -): D^b(A\text{--}\mathrm{mod}) \to D^b(\mathrm{mod}\text{--}B)$ と一致する

$X \in K^b(\mathrm{add}M)$ とする。$I \in K^b({}_A\mathcal{I})$ と擬同型 $X \to I$ を取る。$F(X) \to F(I)$ が擬同型を示せば良い

$$
\begin{aligned}
  H^i(F(X)) &\simeq H^i(\mathrm{Hom}_A^\cdot(M, X)) \simeq \mathrm{Hom}_{K^b(A\text{--}\mathrm{mod})}(M, X[i]) \\
  H^i(F(I)) &\simeq H^i(\mathrm{Hom}_A^\cdot(M, I)) \simeq \mathrm{Hom}_{K^b(A\text{--}\mathrm{mod})}(M, I[i])
\end{aligned}
$$

だから、$\mathrm{Hom}_{K^b(A\text{--}\mathrm{mod})}(M, X[i]) \to \mathrm{Hom}_{K^b(A\text{--}\mathrm{mod})}(M, I[i])$ が同型を示せば良い

$$
\begin{array}{ccc}
  \mathrm{Hom}_{K^b(A\text{--}\mathrm{mod})}(M, X[i]) &\to& \mathrm{Hom}_{K^b(A\text{--}\mathrm{mod})}(M, I[i]) \\
  \downarrow{\scriptsize{\sim}} && \downarrow{\scriptsize{\sim}} \\
  \mathrm{Hom}_{D^b(A\text{--}\mathrm{mod})}(M, X[i]) &\xrightarrow{\sim}& \mathrm{Hom}_{D^b(A\text{--}\mathrm{mod})}(M, I[i])
\end{array}
$$

左側が同型なことは、$K^b(\mathrm{add}M) \to D^b(A\text{--}\mathrm{mod})$ が忠実充満なことから従う

逆は、$\otimes^\mathbf{L}_B M: D^b(\mathrm{mod}\text{--}B) \to D^b(A\text{--}\mathrm{mod})$ と一致する

# $D^b(A)$

https://zenn.dev/link/comments/23965a6810b335

$A$: Abel 圏

[Lem]
$D^b(A) \xrightarrow{\sim} D^{-, b}(A)$

本質的全射を示せば良い。$X \in D^{-, b}(A)$ とし、$H^i(X) = 0 \ (i < a)$ とする。$X \to \mathrm{smt}^{\ge a}X$ は擬同型

[Lem]
$D^b(A) \xrightarrow{\sim} D^{+, b}(A)$

本質的全射を示せば良い。$X \in D^{+, b}(A)$ とし、$H^i(X) = 0 \ (i > b)$ とする。$\mathrm{smt}^{\le b}X \to X$ は擬同型

# 一般化

$A$: 環
$M$: $A$ 加群
$B \coloneqq \mathrm{End}_A(M)$

$A$ 加群 $X$ に対して、$\mathrm{add}X \subset A\text{--}\mathrm{Mod}$ を $X^n$ の直和因子たちがなす充満部分圏とする
$\mathrm{add}A$ は有限射影 $A$ 加群たちがなす充満部分圏 ${}_A\mathcal{P}$ と一致する

$M$ は $A \otimes_\mathbb{Z} B$ 加群だが、以下の条件を満たすとする

(T1) $A\text{--}\mathrm{dim}(M) \eqqcolon r < \infty$。つまり、有限射影 $A$ 加群による分解 $0 \to P_r \to \cdots \to P_0 \to M \to 0$ が存在する
(T2) $\mathrm{Ext}_A^i(M, M) = 0 \ (i > 0)$
(T3) $M\text{--}\mathrm{codim}({}_AA) < \infty$。つまり、$\mathrm{add}M$ による分解 $0 \to {}_AA \to M^0 \to \cdots \to M^s \to 0$ が存在する

$r' \coloneqq B\text{--}\mathrm{dim}({}_BM) \le M\text{--}\mathrm{codim}({}_AA) < \infty$

$0 \to A \to M^0 \to \cdots \to M^s \to 0$ を $\mathrm{add}M$ による分解とする。(T2) から $M^i$ は $\mathrm{Hom}_A(-, M)$ に関して acyclic だから、$D^b(B\text{--}\mathrm{Mod})$ 内で

$$
\mathrm{Hom}_A^\cdot(M^\cdot, M) = \mathbf{R}\mathrm{Hom}_A(A, M) = \mathrm{Hom}_A(A, M) = {}_BM
$$

よって

$$
0 \to \mathrm{Hom}_A(M^s, M) \to \cdots \to \mathrm{Hom}_A(M^0, M) \to {}_BM \to 0
$$

は有限射影 $B$ 加群による分解

$\mathrm{proj. dim} M < \infty$ だから

$$
F \coloneqq \mathbf{R}\mathrm{Hom}_A(M, -): D^b(A\text{--}\mathrm{Mod}) \to D^b(\mathrm{Mod}\text{--}B)
$$

がある

$X \in D^b(A\text{--}\mathrm{Mod})$ は $X^i = 0 \ (i \not\in [a, b])$ とする。$I \in K^{+, b}({}_A\mathrm{Inj})$ と擬同型 $X \to I$ で $I^i = 0 \ (i < a)$ を満たすものを取る。$F(X) = \mathrm{Hom}_A^\cdot(M, I)$

$$
0 \to Z_I^b \to I^b \to I^{b + 1} \to \cdots
$$

は $Z_I^b$ の単射分解。$i > b$ に対して、$H^i(F(X)) = \mathrm{Ext}_A^{i - b}(M, Z_I^b)$。よって、$i > b + r$ ならば $H^i(F(X)) = 0$ であり、$H^i(F(X)) = 0 \ (i \not\in [a, b + r])$

$\mathrm{proj. dim} {}_BM < \infty$ だから

$$
G \coloneqq - \otimes_B^\mathbf{L} M: D^b(\mathrm{Mod}\text{--}B) \to D^b(A\text{--}\mathrm{Mod})
$$

がある

$Y \in D^b(\mathrm{Mod}\text{--}B)$ は $Y^i = 0 \ (i \not\in [a, b])$ とする。$P \in K^{-, b}(\mathrm{Proj}_B)$ と擬同型 $P \to Y$ で $P^i = 0 \ (i > b)$ を満たすものを取る。$G(Y) = P \otimes_B M$

$$
\cdots \to P^{a - 1} \to P^a \to P^a / B^a \to 0
$$

は $P^a / B^a$ の射影分解。$i < a$ に対して、$H^i(G(Y)) = \mathrm{Tor}^B_{a - i}(P^a / B^a, {}_BM)$。よって、$i < a - r'$ ならば $H^i(G(Y)) = 0$ であり、$H^i(G(Y)) = 0 \ (i \not\in [a - r', b])$

$D^b(A\text{--}\mathrm{Mod}) \simeq K^{+, b}({}_A\mathrm{Inj})$, $D^b(\mathrm{Mod}\text{--}B) \simeq K^{-, b}(\mathrm{Proj}_B)$ だが、$I \in K^{+, b}({}_A\mathrm{Inj})$, $P \in K^{-, b}(\mathrm{Proj}_B)$ に対して

$$
\begin{aligned}
  \mathrm{Hom}_{D(\mathrm{Mod}\text{--}B)}(P, F(I)) &\simeq \mathrm{Hom}_{K(\mathrm{Mod}\text{--}B)}(P, \mathrm{Hom}_A^\cdot(M, I)) \\
  &\simeq \mathrm{Hom}_{K(A\text{--}\mathrm{Mod})}(P \otimes_B M, I) \\
  &\simeq \mathrm{Hom}_{D(A\text{--}\mathrm{Mod})}(G(P), I)
\end{aligned}
$$

よって、$X \in D^b(A\text{--}\mathrm{Mod})$, $Y \in D^b(\mathrm{Mod}\text{--}B)$ に対して

$$
\mathrm{Hom}_{D^b(\mathrm{Mod}\text{--}B)}(Y, F(X)) \simeq \mathrm{Hom}_{D^b(A\text{--}\mathrm{Mod})}(G(Y), X)
$$

$Y = F(X)$ として、$\mathrm{id}_{F(X)}$ に対応する射を考えれば、自然変換 $\varepsilon_X: G(F(X)) \to X$ ができる。$X = G(Y)$ として、$\mathrm{id}_{G(Y)}$ に対応する射を考えれば、自然変換 $\eta_Y: Y \to F(G(Y))$ ができる

$Y_\lambda \in D^b(\mathrm{Mod}\text{--}B) \ (\lambda \in \Lambda)$ とする。$a, b$ が存在して、$Y_\lambda^i = 0 \ (i \not\in [a, b])$ ならば

$$
G\left(\bigoplus_{\lambda \in \Lambda} Y_\lambda\right) \simeq \bigoplus_{\lambda \in \Lambda} G(Y_\lambda)
$$

$F$ に関しても以下が成り立つ。$X_\lambda \in D^b(A\text{--}\mathrm{Mod}) \ (\lambda \in \Lambda)$ とする。$a, b$ が存在して、$X_\lambda^i = 0 \ (i \not\in [a, b])$ ならば

$$
F\left(\bigoplus_{\lambda \in \Lambda} X_\lambda\right) \simeq \bigoplus_{\lambda \in \Lambda} F(X_\lambda)
$$

$X \coloneqq \bigoplus_{\lambda \in \Lambda} X_\lambda \in D^b(A\text{--}\mathrm{Mod})$ とおく。$\bigoplus_{\lambda \in \Lambda} F(X_\lambda) \to F(X)$ が同型を示せば良い。任意の $k$ に対して

$$
\bigoplus_{\lambda \in \Lambda} H^k(F(X_\lambda)) \to H^k(F(X))
$$

が Abel 群として同型なことを示せば良い。有限射影 $A$ 加群による分解 $0 \to P_r \to \cdots \to P_0 \to M \to 0$ を取る。Abel 群として

$$
\begin{aligned}
  H^k(F(X)) &\simeq H^k(\mathrm{Hom}_A^\cdot(P_\cdot, X)) \\
  &\simeq \bigoplus_{\lambda \in \Lambda} H^k(\mathrm{Hom}_A^\cdot(P_\cdot, X_\lambda)) \\
  &\simeq \bigoplus_{\lambda \in \Lambda} H^k(F(X_\lambda))
\end{aligned}
$$

から従う

[Lem]
任意の $Y \in D^b(\mathrm{Mod}\text{--}B)$ に対して、$\eta_Y: Y \to F(G(Y))$ は同型

まず、$Y = B_B$ の場合を考える。$G(B_B) = M$ であり、(T2) から $F(M) = B_B$ なことから従う。よって、$Y \in \mathrm{Proj}_B$ でも成り立つ。$\mathrm{Proj}_B \subset K^b(\mathrm{Proj}_B)$ は generating subcategory だから、$Y \in K^b(\mathrm{Proj}_B)$ でも成り立つ。最後に、$Y \in K^{-, b}(\mathrm{Proj}_B)$ とする。$H^i(Y) = 0 \ (i < a)$ とする。任意の $n$ に対して、短完全列 $0 \to Y^{> n} \to Y \to Y^{\le n} \to 0$ から $D^b(\mathrm{Mod}\text{--}B)$ の特三角

$$
Y^{> n} \to Y \to Y^{\le n} \to Y^{> n}[1]
$$

が誘導される。しばらく $n \le a$ で固定する。$H^i(Y^{\le n}) = 0 \ (i \ne n)$ だから $H^i(F(G(Y^{\le n}))) = 0 \ (i \not\in [n - r', n + r])$。$i > n + r + 1$ ならば

$$
\begin{array}{ccc}
  H^i(Y^{> n}) &\xrightarrow{\sim}& H^i(Y) \\
  \downarrow{\scriptsize{\sim}} && \downarrow \\
  H^i(F(G(Y^{> n}))) &\xrightarrow{\sim}& H^i(F(G(Y)))
\end{array}
$$

よって、$i > n + r + 1$ ならば $H^i(Y) \xrightarrow{\sim} H^i(F(G(Y)))$。$n$ を動かせば、$D^b(\mathrm{Mod}\text{--}B)$ 内で $Y \xrightarrow{\sim} F(G(Y))$

[Lem]
任意の $X \in D^b(A\text{--}\mathrm{Mod})$ に対して、$\varepsilon_X: G(F(X)) \to X$ は同型

まず、$X = M$ の場合は容易。よって、$X \in K^b(\mathrm{add}M)$ でも成り立つ。(T3) から $X = {}_AA$ でも成り立つから、$X \in K^b({}_A\mathrm{Proj})$ でも成り立つ。最後に、$X \in K^{-, b}({}_A\mathrm{Proj})$ とする。$H^i(X) = 0 \ (i < a)$ とする。任意の $n$ に対して、短完全列 $0 \to X^{> n} \to X \to X^{\le n} \to 0$ から $D^b(A\text{--}\mathrm{Mod})$ の特三角

$$
X^{> n} \to X \to X^{\le n} \to X^{> n}[1]
$$

が誘導される。しばらく $n \le a$ で固定する。$H^i(X^{\le n}) = 0 \ (i \ne n)$ だから $H^i(G(F(X^{\le n}))) = 0 \ (i \not\in [n - r', n + r])$。$i > n + r + 1$ ならば

$$
\begin{array}{ccc}
  H^i(X^{> n}) &\xrightarrow{\sim}& H^i(X) \\
  \uparrow{\scriptsize{\sim}} && \uparrow \\
  H^i(G(F(X^{> n}))) &\xrightarrow{\sim}& H^i(G(F(X)))
\end{array}
$$

よって、$i > n + r + 1$ ならば $H^i(G(F(X))) \xrightarrow{\sim} H^i(X)$。$n$ を動かせば、$D^b(A\text{--}\mathrm{Mod})$ 内で $G(F(X)) \xrightarrow{\sim} X$

[Thm]
(T1) 〜 (T3) が成り立てば、$F, G$ によって

$$
D^b(A\text{--}\mathrm{Mod}) \simeq D^b(\mathrm{Mod}\text{--}B)
$$

[Lem]
$R$: 環
$X$: $R$ 加群
$R\text{--}\mathrm{dim}(X) < \infty$ ならば

$$
R\text{--}\mathrm{dim}(X) = \max \{ i \ge 0 \mid \mathrm{Ext}_R^i(X, R) \ne 0 \} = \mathrm{proj. dim} X
$$

$r \coloneqq R\text{--}\mathrm{dim}(X)$ とする。$r = -\infty, 0$ の場合は容易。$r \ge 1$ とする。$\mathrm{Ext}_R^r(X, R) \ne 0$ を示せば良い。$0 \to P_r \to \cdots \to P_0 \to X \to 0$ を有限射影加群による分解とする。$\mathrm{Ext}_R^r(X, P_r) \ne 0$ を示せば良い。$0 \to P_r \to P_{r - 1} \to Z^{r - 2} \to 0$ は分裂しないから

$$
0 \ne \mathrm{Ext}_R^1(Z^{r - 2}, P_r) \simeq \mathrm{Ext}_R^r(X, P_r)
$$

[Lem]
$\mathrm{proj. dim} {}_BM = B\text{--}\mathrm{dim}({}_BM) = M\text{--}\mathrm{codim}({}_AA) = A\text{--}\mathrm{dim}(M) = \mathrm{proj. dim} M$

[$M\text{--}\mathrm{codim}({}_AA) \le A\text{--}\mathrm{dim}(M)$]
$0 \to A \to M^0 \to \cdots \to M^s \to 0$ を $\mathrm{add}M$ による分解とする。$Q \coloneqq \mathrm{Hom}_A^\cdot(M, M^\cdot) \in K^b(\mathcal{P}_B)$ とする。(T2) から $M^i$ は $\mathrm{Hom}_A(M, -)$ に関して acyclic だから、$\mathbf{R}\mathrm{Hom}_A(M, A) = Q$。よって、$H^i(Q) = 0 \ (i \not\in [0, r])$。$Q$ は上に有界だから、短完全列に分解して上から分裂させていけば、$Z_Q^r$ が有限射影的なことがわかる。よって、$Q' \coloneqq \mathrm{smt}^{\le r}Q$ も有限射影加群からなる。さらに、擬同型 $Q' \to Q$ は $K^b(\mathcal{P}_B)$ 内の同型 $Q' \simeq Q$ になる。$- \otimes_B M$ を適用すると、$K^b(\mathrm{add}M)$ 内で $Q' \otimes_B M \simeq M^\cdot$。よって、$A$ は長さ $r$ の $\mathrm{add}M$ による分解を持つ

[$B\text{--}\mathrm{dim}({}_BM) \ge A\text{--}\mathrm{dim}(M)$]
$\mathrm{Ext}_A^i(M, A) \simeq \mathrm{Ext}_B^i({}_BM, B)$ を示せば良い

$$
\begin{aligned}
  \tilde{F} &\coloneqq \mathrm{Hom}_A(-, M): (A\text{--}\mathrm{Mod})^\mathrm{op} \to B\text{--}\mathrm{Mod} \\
  \tilde{G} &\coloneqq \mathrm{Hom}_B(-, {}_BM): (B\text{--}\mathrm{Mod})^\mathrm{op} \to A\text{--}\mathrm{Mod}
\end{aligned}
$$

は $\mathrm{add}M$ と ${}_B\mathcal{P}$ の反変圏同値を誘導する。$0 \to A \to M^0 \to \cdots \to M^s \to 0$ を $\mathrm{add}M$ による分解とする

$$
0 \to \tilde{F}(M^s) \to \cdots \to \tilde{F}(M^0) \to {}_BM \to 0
$$

は有限射影 $B$ 加群による分解だったが

$$
\begin{aligned}
  \mathbf{R}\mathrm{Hom}_A(M, A) &\simeq \mathrm{Hom}_A^\cdot(M, M^\cdot) \\
  &\simeq \mathrm{Hom}_B^\cdot(\tilde{F}(M^\cdot), \tilde{F}(M)) \\
  &\simeq \mathrm{Hom}_B^\cdot(\tilde{F}(M^\cdot), B) \\
  &\simeq \mathbf{R}\mathrm{Hom}_B({}_BM, B)
\end{aligned}
$$

# 森田同値

https://zenn.dev/ryoaq/books/mathematical-notes/viewer/math15#basic-ring

$A$: 環

有限射影加群 $P$ が ${}_AA \in \mathrm{add}P$ を満たすとき、$P$ を森田 progenerator という

$A$ が左 Artin 環ならば、$P$ が森田 progenerator $\Leftrightarrow$ 全ての PIM の同型類を含む PIM の有限直和

[Thm]
$P$: 森田 progenerator
$B \coloneqq \mathrm{End}_A(P)$ とすると、$F \coloneqq \mathrm{Hom}_A(P, -): A\text{--}\mathrm{Mod} \to \mathrm{Mod}\text{--}B$ と $G \coloneqq - \otimes_B P: \mathrm{Mod}\text{--}B \to A\text{--}\mathrm{Mod}$ によって

$$
A\text{--}\mathrm{Mod} \simeq \mathrm{Mod}\text{--}B
$$

