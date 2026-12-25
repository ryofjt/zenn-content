---
title: "math15"
---

# Krull-Schmidt 圏

https://zenn.dev/ryoaq/books/mathematical-notes/viewer/math6#krull%E2%80%93schmidt-%E3%81%AE%E5%AE%9A%E7%90%86

加法圏 $A$ が Krull-Schmidt 圏とは、任意の $X \in A$ が分解 $X = X_1 \oplus \cdots \oplus X_n$ で $\mathrm{End}_A(X_i)$ が局所環になるものを持つことをいう

$X$ が直既約 $\Leftrightarrow$ $\mathrm{End}_A(X)$ が局所環
$\Leftarrow$ は任意の加法圏で成り立つことに注意

[Krull-Schmidt-Azumaya の定理]
$A$: 加法圏
$M \in A$

$$
M = N_1 \oplus \cdots \oplus N_n = L_1 \oplus \cdots \oplus L_l
$$

を有限直和への 2 通りの分解とする。$\mathrm{End}_A(N_i), \mathrm{End}_A(L_j)$ が局所環とすると、$n = l$ かつ $\sigma \in \mathfrak{S}_n$ が存在して

$$
M = N_1 \oplus \cdots \oplus N_i \oplus L_{\sigma(i + 1)} \oplus \cdots \oplus L_{\sigma(n)}
$$

単なる同型ではなく $M$ での内部直和として等号で成り立つことに注意する

$R \coloneqq \mathrm{End}_A(M)$ とする。加法的関手 $F \coloneqq \mathrm{Hom}(M, -): A \to \mathrm{Mod}\text{--}R$ を考える。$X, Y \in A$ に対して、$X$ が $M$ の直和因子ならば

$$
F: \mathrm{Hom}_A(X, Y) \to \mathrm{Hom}_R(F(X), F(Y))
$$

は全単射を示す。$i: X \to M$, $p: M \to X$ とする。$F(f)(p) \circ i = f$ だから単射。また、任意の $\varphi \in \mathrm{Hom}_R(F(X), F(Y))$ に対して、$\varphi(p) \circ i: X \to Y$ を考えれば、任意の $a: M \to X$ に対して

$$
F(\varphi(p) \circ i)(a) = \varphi(p) \circ (i \circ a) = \varphi(p \circ i \circ a) = \varphi(a)
$$

$\mathrm{End}_R(F(N_i)) \simeq \mathrm{End}_A(N_i), \mathrm{End}_R(F(L_j)) \simeq \mathrm{End}_A(L_j)$ は局所環。$R$ 加群に関する Krull-Schmidt-Azumaya の定理から、$n = l$ かつ $\sigma \in \mathfrak{S}_n$ が存在して

$$
F(M) = F(N_1) \oplus \cdots \oplus F(N_i) \oplus F(L_{\sigma(i + 1)}) \oplus \cdots \oplus F(L_{\sigma(n)})
$$

よって、$M = N_1 \oplus \cdots \oplus N_i \oplus L_{\sigma(i + 1)} \oplus \cdots \oplus L_{\sigma(n)}$

Krull-Schmidt 圏において、直既約分解の一意性が成り立つ

$k$: 体
$k$ 線形圏 $C$ が Hom-finite とは、任意の $X, Y \in C$ に対して、$\mathrm{dim}_k \mathrm{Hom}_C(X, Y) < \infty$ が成り立つことをいう

Hom-finite な $k$ 線形圏 $C$ に対して、直既約な $X \in C$ の $\mathrm{End}_C(X)$ が局所環ならば、Krull-Schmidt 圏

任意の $M \in C$ が直既約分解を持つことを示せば良い。$\mathrm{dim}_k \mathrm{End}_C(X)$ に関する帰納法を使えば良い

$0$ でない左 Artin 環 $R$ の冪等元が $0$ と $1$ のみならば、$R$ は局所環

${}_RR$ は長さ有限かつ直既約だから、$\mathrm{End}_R({}_RR) \simeq R^\mathrm{op}$ は局所環

$k$: 体
$A$: 有限次元 $k$ 代数
有限次元 $A$ 加群のなす圏を $A\text{--}\mathrm{mod}$ とする。$K^b(A\text{--}\mathrm{mod})$ は Hom-finite かつ Krull-Schmidt な $k$ 線形三角圏

Hom-finite なことは明らか。$X \in K^b(A\text{--}\mathrm{mod})$ は直既約とする。$\bar{e} \in \mathrm{End}_{K^b(A\text{--}\mathrm{mod})}(X) = \mathrm{End}_{C^b(A\text{--}\mathrm{mod})}(X) / \sim$ は冪等とする

https://zenn.dev/ryoaq/books/mathematical-notes/viewer/math6#%E7%9B%B4%E6%97%A2%E7%B4%84%E5%8A%A0%E7%BE%A4

Fitting lemma から、$C^b(A\text{--}\mathrm{mod})$ 内で $X = \mathrm{Im}(e^n) \oplus \mathrm{Ker}(e^n)$。$X$ は $K^b(A\text{--}\mathrm{mod})$ 内で直既約だから、$\bar{e}$ は同型または $0$

$k$: 体
$A$: 有限次元 $k$ 代数
有限次元 $A$ 加群のなす圏を $A\text{--}\mathrm{mod}$ とする。$D^b(A\text{--}\mathrm{mod})$ は Hom-finite かつ Krull-Schmidt な $k$ 線形三角圏

まず、Hom-finite を示す。$X, Y \in D^b(A\text{--}\mathrm{mod})$ とする。$A\text{--}\mathrm{mod}$ は充分射影的対象を持つから、$K$-projective な $P \in K^-(A\text{--}\mathrm{mod})$ と擬同型 $P \to X$ が存在する。$\mathrm{Hom}_{D^b(A\text{--}\mathrm{mod})}(X, Y) \simeq \mathrm{Hom}_{D^-(A\text{--}\mathrm{mod})}(X, Y) \simeq \mathrm{Hom}_{K^-(A\text{--}\mathrm{mod})}(P, Y)$ から従う

$M \in C(A\text{--}\mathrm{mod})$ が $J(A)$-minimal とは、$d(M^n) \subset J(A)M^{n + 1}$ が成り立つことと定義する

$M \in C(A\text{--}\mathrm{mod})$ が $J(A)$-minimal ならば、両側イデアル $I(M) \coloneqq \{ f \sim 0 \} \subset \mathrm{End}_{C(A\text{--}\mathrm{mod})}(M)$ は冪零

$J(A)$ が冪零なことから従う

$P \in C^-(A\text{--}\mathrm{mod})$ は射影加群からなるとする。$J(A)$-minimal な $Q \in C^-(A\text{--}\mathrm{mod})$ と可縮な $N \in C^-(A\text{--}\mathrm{mod})$ が存在して、$P \simeq Q \oplus N$。特に、$Q$ は射影加群からなり、$K^-(A\text{--}\mathrm{mod})$ 内で $P \simeq Q$

$P^n = 0 \ (n > 0)$ として良い。$Q_0 \coloneqq P$ とする。$Q_k \in C^-(A\text{--}\mathrm{mod}) \ (k < 0)$ を

$$
Q_{k + 1} \simeq Q_k \oplus (\cdots 0 \to \overset{k}{N_k} = \overset{k + 1}{N_k} \to 0 \cdots)
$$

かつ $d(Q_k^j) \subset J(A)Q_k^{j + 1} \ (j \ge k)$ が成り立つように構成する。$Q_k \ (k \le 0)$ まで構成できたとする。$Q_k^k = R_1 \oplus \cdots \oplus R_l$ と PIM に分解する。$\bar{d}_1: Q_k^{k - 1} \xrightarrow{d} Q_k^k \to R_1 / J(A)R_1$ が $0$ でないとする。$R_1 / J(A)R_1$ は単純だから、$\bar{d}_1$ は全射。$d_1: Q_k^{k - 1} \xrightarrow{d} Q_k^k \to R_1$ とすると、$\mathrm{Im}d_1 + J(A)R_1 = R_1$ だから $R_1 / \mathrm{Im}d_1 = J(A)(R_1 / \mathrm{Im}d_1)$。よって、中山の補題から $R_1 / \mathrm{Im}d_1 = 0$ となり、$d_1: Q_k^{k - 1} \to R_1$ は全射。$R_1$ は射影加群だから、section $s: R_1 \to Q_k^{k - 1}$ が取れる

$$
\begin{aligned}
  Q_k &= (\cdots \to 0 \to \overset{k - 1}{s(R_1)} \xrightarrow{\sim} \overset{k}{d(s(R_1))} \to 0 \to \cdots) \\
  &\qquad \oplus (\cdots \to Q_k^{k - 2} \to \mathrm{Ker}d_1 \to \bigoplus_{i \ne 1} R_i \to Q_k^{k + 1} \to \cdots)
\end{aligned}
$$

この操作を繰り返せば良い

[$D^b(A\text{--}\mathrm{mod})$ が Krull-Schmidt なことの証明]
$X \in D^b$ は直既約とする。$\mathrm{End}_{D^b}(X)$ が局所環を示せば良い。射影加群からなる $P \in C^-$ と擬同型 $P \to X$ をとる。$P$ は $J(A)$-minimal として良い。$P$ は $K^-$ 内で直既約なことを示す。$K^-$ 内で $P = A \oplus B$ とする。ある $N$ が存在して、$A \to \mathrm{smt}^{\ge -N} A$, $B \to \mathrm{smt}^{\ge -N} B$ は擬同型。$X$ は $D^b$ 内で直既約だから、$D^b$ 内で $\mathrm{smt}^{\ge -N} A = 0$ or $\mathrm{smt}^{\ge -N} B = 0$。$\mathrm{smt}^{\ge -N} A = 0$ とする。$A$ は acyclic だが、$K$-projective だから、$\mathrm{Hom}_{K^-}(A, A) = \mathrm{Hom}_{D^-}(A, A) = 0$。よって、$K^-$ 内で $A = 0$。$\mathrm{End}_{D^b}(X) \simeq \mathrm{End}_{D^-}(P) \simeq \mathrm{End}_{K^-}(P)$ が局所環を示せば良い。$\bar{e} \in \mathrm{End}_{K^-}(P) = \mathrm{End}_{C^-}(P) / I(P)$ は冪等とする

https://zenn.dev/ryoaq/books/mathematical-notes/viewer/math6#%E5%86%AA%E7%AD%89%E5%85%83

$I(P)$ は冪零な両側イデアルだから、$\bar{e}$ の持ち上げ $e \in \mathrm{End}_{C^-}(P)$ で冪等なものが存在する。$P$ は $K^-$ 内で直既約だから、$\bar{e} = 0$ or $\bar{e} = 1$

[おまけ]
$M \in C(A\text{--}\mathrm{mod})$ は $J(A)$-minimal とする。$f: M \to M$ がホモトピー同値ならば、$f$ は $C(A\text{--}\mathrm{mod})$ の同型

$g: M \to M$ と $u, v \in I(M)$ が存在して、$fg = 1 - u$ かつ $gf = 1 - v$。$u, v$ が冪零なことから従う

# $\mathrm{rad}_A(X, Y)$

$A$: 加法圏

[Lem]
$a: X \to Y$, $b: Y \to X$ に対して、$1 - ab$ が可逆ならば、$1 - ba$ も可逆

$u \coloneqq (1 - ab)^{-1}$ とする。$v \coloneqq 1 + bua$ とすると、$v(1 - ba) = (1 - ba)v = 1$

$X, Y \in A$ に対して

$$
\begin{aligned}
  \mathrm{rad}_A(X, Y) &\coloneqq \{ f \in \mathrm{Hom}_A(X, Y) \mid \forall s \in \mathrm{Hom}_A(Y, X), 1 - sf \text{ が可逆} \} \\
  &= \{ f \in \mathrm{Hom}_A(X, Y) \mid \forall r \in \mathrm{Hom}_A(Y, X), 1 - fr \text{ が可逆} \}
\end{aligned}
$$

と定義する

以下が成り立つ
(A) $\mathrm{rad}_A(X, Y) \subset \mathrm{Hom}_A(X, Y)$ は部分群
(B) $f \in \mathrm{rad}_A(X, Y)$, $g: X' \to X$, $h: Y \to Y'$ とすると、$hfg \in \mathrm{rad}_A(X', Y')$
(C) $f \in \mathrm{Hom}_A(\bigoplus_j Y_j, \bigoplus_i X_i)$ に対して、$f \in \mathrm{rad}_A(\bigoplus_j Y_j, \bigoplus_i X_i)$ $\Leftrightarrow$ $f_{ij} \in \mathrm{rad}_A(Y_j, X_i)$

(A) $f_1, f_2 \in \mathrm{rad}_A(X, Y)$ とすると、任意の $s: Y \to X$ に対して

$$
1 - s(f_1 + f_2) = (1 - sf_1)(1 - (1 - sf_1)^{-1}sf_2)
$$

${}$(B) 任意の $s: Y' \to X'$ に対して、$1 - shfg$ が可逆 $\Leftrightarrow$ $1 - gshf$ が可逆

(C) (A), (B) から従う

以降、$A$ は Krull-Schmidt 圏とする

$X, Y \in A$ が直既約ならば

$$
\mathrm{rad}_A(X, Y) = \{ f \in \mathrm{Hom}_A(X, Y) \mid f \text{ は同型でない} \}
$$

$f \in \mathrm{Hom}_A(X, Y)$ が同型ならば、$f \not\in \mathrm{rad}_A(X, Y)$。$f \not\in \mathrm{rad}_A(X, Y)$ とする。ある $s: Y \to X$ が存在して、$1 - sf$ は可逆でない。$\mathrm{End}_A(X)$ は局所環だから、$sf$ は可逆。$t \coloneqq (sf)^{-1}s$ とする。$tf = 1$。$ft$ は冪等。$Y$ は直既約だから、$ft = 1$ or $ft = 0$。$ft = 0$ と仮定すると、$1 = tftf = 0$ となって矛盾する

$X = \bigoplus_i X_i$, $Y = \bigoplus_j Y_j$ を直既約分解とする。$f: Y \to X$ に対して、$f \in \mathrm{rad}_A(X, Y)$ $\Leftrightarrow$ 全ての $f_{ij}$ が同型でない

$X$ は直既約で、$Y = \bigoplus_j Y_j$ を直既約分解とする。$f: Y \to X$ が retraction $\Leftrightarrow$ ある $f_j$ が同型。特に、$f \not\in \mathrm{rad}_A(Y, X)$ とも同値

$\Leftarrow$ は容易。$f: Y \to X$ は retraction とする。ある $s: X \to Y$ が存在して、$fs = 1$。$\sum_j f_j s_j = 1$ だから、ある $j_0$ が存在して、$f_{j_0} s_{j_0}$ は同型。上と同じ議論で、$f_{j_0}$ は同型になる

$Z$ は直既約で、$Y = \bigoplus_j Y_j$ を直既約分解とする。$f: Z \to Y$ が section $\Leftrightarrow$ ある $f_j$ が同型。特に、$f \not\in \mathrm{rad}_A(Z, Y)$ とも同値

# Section, retraction

加法圏 $C$ が

- Abel 圏
- 三角圏
- Krull-Schmidt 圏

のいずれかならば、retraction は $X \oplus Z \to X$ と section は $X \to X \oplus Z$ と同型

Abel 圏の場合は明らか。三角圏の場合は、分裂三角の特徴付けから従う。Krull-Schmidt 圏の場合を考える。Section の方のみ示す。$s: X \to Y$ は section だとする。$X = \bigoplus_{i = 1}^r X_i$ と直既約分解する。$r$ に関する帰納法を使う。$r = 0$ の場合は明らか。$r = 1$ の場合も $Y$ を直既約分解すればわかる。$r \ge 2$ とする。$X = X_1 \oplus X'$ とする。$s = (s_1, t): X \oplus X' \to Y$ とする。$s$ は section だから、$s_1$ も section。$r = 1$ の場合から、$Y \simeq X_1 \oplus Y'$ が存在して、$s = \begin{pmatrix} 1 & a \\ 0 & s' \end{pmatrix}: X_1 \oplus X' \to X_1 \oplus Y'$ と表せる。$s$ は section だから、$s'$ も section。よって、帰納法の仮定から、$Y' \simeq X' \oplus Y''$ が存在して、$s = \begin{pmatrix} 1 & a \\ 0 & 1 \\ 0 & 0 \end{pmatrix}: X_1 \oplus X' \to X_1 \oplus X' \oplus Y''$

$$
\begin{pmatrix}
  1 & -a & 0 \\
  0 & 1 & 0 \\
  0 & 0 & 1
\end{pmatrix} \begin{pmatrix}
  1 & a \\
  0 & 1 \\
  0 & 0
\end{pmatrix} = \begin{pmatrix}
  1 & 0 \\
  0 & 1 \\
  0 & 0
\end{pmatrix}
$$

から従う

# Auslander-Reiten 三角

$C$: Krull-Schmidt な三角圏

特三角 $X \to Y \to Z \xrightarrow{w} X[1]$ が AR 三角とは、以下の (AR1) 〜 (AR3) を満たすことをいう

(AR1) $X, Z$ は直既約
(AR2) $w \ne 0$ ($\Leftrightarrow$ 分裂三角でない)
(AR3) $W \to Z$ が retraction でないならば、$W \to Y$ が存在して

$$
\begin{array}{ccc}
  && W \\
  & \swarrow & \downarrow \\
  Y &\to& Z
\end{array}
$$

${}$(AR3) は以下の (AR3') と同値

(AR3') $f: W \to Z$ が retraction でないならば、$wf = 0$

$\mathrm{Hom}_C(W, -)$ がコホモロジー的なことから従う

また、(AR3) は以下の (AR3'') とも同値

(AR3'') 任意の直既約な $W$ と同型でない $W \to Z$ に対して、$W \to Y$ が存在して

$$
\begin{array}{ccc}
  && W \\
  & \swarrow & \downarrow \\
  Y &\to& Z
\end{array}
$$

$C$ が AR 三角を持つとは、任意の直既約な $Z \in C$ に対して、AR 三角 $X \to Y \to Z \to X[1]$ が存在することをいう

# AR 三角の双対性

$C$: Krull-Schmidt な三角圏

$X \xrightarrow{u} Y \xrightarrow{v} Z \xrightarrow{w} X[1]$ を AR 三角とする。$f: X \to W$ が section でないならば、$Y \to W$ が存在して

$$
\begin{array}{ccc}
  X &\to& Y \\
  \downarrow & \swarrow & \\
  W &&
\end{array}
$$

${}$(MV) から

$$
\begin{array}{ccccccc}
  Z[-1] &\xrightarrow{-w[-1]}& X &\to& Y &\to& Z \\
  \parallel && \downarrow && \downarrow{\scriptsize{h}} && \parallel \\
  Z[-1] &\xrightarrow{-f \circ w[-1]}& W &\xrightarrow{a}& E &\xrightarrow{b}& Z
\end{array}
$$

かつ

$$
X \to W \oplus Y \xrightarrow{(a, -h)} E \xrightarrow{-w \circ b} X[1]
$$

は特三角。$\mathrm{Hom}_C(-, W)$ はコホモロジー的だから、$f \circ w[-1] = 0$ を示せば良い。回転すると

$$
\begin{array}{ccccccc}
  X &\to& Y &\to& Z &\to& X[1] \\
  \downarrow && \downarrow{\scriptsize{h}} && \parallel && \downarrow{\scriptsize{f[1]}} \\
  W &\xrightarrow{a}& E &\xrightarrow{b}& Z &\xrightarrow{f[1] \circ w}& W[1]
\end{array}
$$

下の特三角が分裂すること、つまり $b$ が retraction になることを示せば良い。$b$ が retraction でないと仮定する。(AR3) から、$s: E \to Y$ が存在して、$b = vs$。$wb = wvs = 0$ だから、(MV) の特三角が分裂する。よって、$(p, q): W \oplus Y \to X$ が存在して、$pf + qu = \mathrm{id}_X$。$f$ は section ではないから、$pf$ は可逆でない。$\mathrm{End}_C(X)$ は局所環だから、$qu$ は可逆。よって、元の AR 三角も分裂してしまい、矛盾する。よって、$b$ は retraction

# AR 三角の性質

$C$: Krull-Schmidt な三角圏

$h: X \to Y$ が既約とは、$h$ が section でも retraction でもなく、$h = h_2 \circ h_1$ とすると、$h_1$ が section または $h_2$ が retraction になることをいう

$X, Y$: 直既約
$f: X \to Y$ が既約 $\Leftrightarrow$ $f \in \mathrm{rad}_C(X, Y) \setminus \mathrm{rad}^2_C(X, Y)$

AR 三角 $X \xrightarrow{u} Y \xrightarrow{v} Z \xrightarrow{w} X[1]$ に対して、以下が成り立つ

(1) $Z$ に対して、AR 三角は一意的
(2) $Y \ne 0$ ならば、$u, v$ は既約
(3) $W \to Z$ が既約ならば、section $W \to Y$ が存在して

$$
\begin{array}{ccc}
  && W \\
  & \swarrow & \downarrow \\
  Y &\to& Z
\end{array}
$$

${}$(4) $f: X \to W$ が既約ならば、retraction $Y \to W$ が存在して

$$
\begin{array}{ccc}
  X &\to& Y \\
  \downarrow & \swarrow & \\
  W &&
\end{array}
$$

${}$(1) $X' \xrightarrow{u'} Y' \xrightarrow{v'} Z \xrightarrow{w'} X'[1]$ も AR 三角だとする。$Y' \to Z$ は retraction ではないから

$$
\begin{array}{ccccccc}
  X &\to& Y &\to& Z &\to& X[1] \\
  \uparrow{\scriptsize{f}} && \uparrow && \parallel && \uparrow{\scriptsize{f[1]}} \\
  X' &\to& Y' &\to& Z &\to& X'[1]
\end{array}
$$

$f$ が同型を示せば良い。$f$ が同型でないと仮定する。$s: Y' \to X$ が存在して、$f = su'$。$w = f[1]w' = s[1]u'[1]w' = 0$ だから、元の AR 三角が分裂してしまう

(2) $v$ が既約のみ示す。$v$ は retraction ではない。$v$ が section だとすると、$Y \to Z \to X[1] \xrightarrow{-u[1]} Y[1]$ は分裂する。$Z \simeq Y \oplus X[1]$ だから、矛盾する。$v$ が $Y \xrightarrow{v_1} W \xrightarrow{v_2} Z$ と表せるとする。$v_2$ が retraction でないとすると、$s: W \to Y$ が存在して、$vs = v_2$

$$
\begin{array}{ccccccc}
  X &\to& Y &\to& Z &\to& X[1] \\
  \downarrow{\scriptsize{f}} && \downarrow{\scriptsize{s \circ v_1}} && \parallel && \downarrow \\
  X &\to& Y &\to& Z &\to& X[1]
\end{array}
$$

$f$ が同型でないと仮定すると、(1) と同じ議論で、AR 三角が分裂してしまう。よって、$f$ は同型で、$s \circ v_1$ も同型。よって、$v_1$ は section

(3) (4) と同様

(4) $f$ は section ではないから、$s: Y \to W$ が存在して、$f = su$。$u$ は section ではないから、$s$ は retraction

[Lem]
$C$: Krull-Schmidt な三角圏
$X \to Y \xrightarrow{v} Z \xrightarrow{w} X[1]$: AR 三角

$$
\begin{array}{ccc}
  X &\to& Y \\
  \downarrow{\scriptsize{f}} && \downarrow{\scriptsize{g}} \\
  X &\to& Y
\end{array}
$$

は可換かつ $f$ が同型ならば、$g$ も同型

$$
\begin{array}{ccccccc}
  X &\to& Y &\to& Z &\to& X[1] \\
  \downarrow && \downarrow && \downarrow{\scriptsize{h}} && \downarrow{\scriptsize{f[1]}} \\
  X &\to& Y &\to& Z &\to& X[1]
\end{array}
$$

と延長する。$h$ が同型を示せば良い。$h$ が同型でないと仮定する。$h$ は retraction ではないから、$s: Z \to Y$ が存在して、$h = vs$。よって、$f[1]w = wh = wvs = 0$。$f$ は同型だから、$w = 0$ となって矛盾する

$C$: Krull-Schmidt な三角圏
$X \to Y \to Z \xrightarrow{w} X[1]$: AR 三角

$$
\begin{array}{ccc}
  Y &\to& Z \\
  \downarrow{\scriptsize{g}} && \downarrow{\scriptsize{h}} \\
  Y &\to& Z
\end{array}
$$

は可換かつ $h$ が同型ならば、$g$ も同型

# Source and sink morphisms

$C$: Krull-Schmidt な三角圏

$u: X \to Y$ が source morphism とは、以下の条件を満たすことをいう
(1) $u$ は section ではない
(2) $f: X \to W$ が section でないならば、$Y \to W$ が存在して

$$
\begin{array}{ccc}
  X &\to& Y \\
  \downarrow & \swarrow & \\
  W &&
\end{array}
$$

${}$(3) $g: Y \to Y$ が $gu = u$ を満たせば、$g$ は同型

$v: Y \to Z$ が sink morphism とは、以下の条件を満たすことをいう
(1) $v$ は retraction ではない
(2) $f: W \to Z$ が retraction でないならば、$W \to Y$ が存在して

$$
\begin{array}{ccc}
  Y &\to& Z \\
  & \nwarrow & \uparrow \\
  && W
\end{array}
$$

${}$(3) $g: Y \to Y$ が $v = vg$ を満たせば、$g$ は同型

[Lem]
$u: X \to Y$ が source morphism ならば、$X$ は直既約。また、$v: Y \to Z$ が sink morphism ならば、$Z$ は直既約

後半のみ示す。$v$ は retraction ではないから、$Z \ne 0$。非自明な分解 $Z = Z_1 \oplus Z_2$ があると仮定する。$i_1: Z_1 \to Z$ は retraction ではないから、$g_1: Z_1 \to Y$ が存在して、$i_1 = vg_1$。$g_2: Z_2 \to Y$ も同様に取れば、$\mathrm{id}_Z = (i_1, i_2) = v \circ (g_1, g_2)$。よって、$v$ が retraction になって矛盾する

$C$ が source morphism を持つとは、任意の直既約な $X$ に対して、source morphism $X \to Y$ が存在することをいう。$C$ が sink morphism を持つとは、任意の直既約な $Z$ に対して、sink morphism $Y \to Z$ が存在することをいう

[Lem]
Source morphism $u: X \to Y$ は $Y \ne 0$ ならば既約。Sink morphism $v: Y \to Z$ は $Y \ne 0$ ならば既約

後半のみ示す。$v$ は定義から retraction ではない。$v$ が section だと仮定する。$r: Z \to Y$ が存在して、$rv = \mathrm{id}_Y$。$vr \in \mathrm{End}_C(Z)$ は冪等で $Z$ は直既約だから、$vr = 0$ or $vr = 1$。後者の場合は $v$ が retraction になって矛盾し、前者の場合は $\mathrm{id}_Y = rvrv = 0$ となって矛盾する。$a: Y \to W$ と $b: W \to Z$ で $v = ba$ と分解するとする。$b$ は retraction でないとして、$a$ が section になることを示す。$f: W \to Y$ が存在して、$b = vf$。$v = vfa$ だから $fa$ は同型で、$a$ は section になる

[Prop]
$X \xrightarrow{u} Y \xrightarrow{v} Z \xrightarrow{w} X[1]$ が AR 三角ならば、$u$ は source morphism かつ $v$ は sink morphism。逆に、source morphism $X \to Y$ は AR 三角 $X \to Y \to Z \to X[1]$ に延長でき、sink morphism $Y \to Z$ は AR 三角 $X \to Y \to Z \to X[1]$ に延長できる

前半は容易。後半を sink morphism に関して示す。まず、特三角 $X \to Y \to Z \to X[1]$ をとる。$X$ が直既約を示せば良い。$X = X_1 \oplus X_2$ とする。$w = \begin{pmatrix} w_1 \\ w_2 \end{pmatrix}: Z \to X_1[1] \oplus X_2[1]$ とする。$w \ne 0$ だから、$w_1 \ne 0$ として良い。特三角 $X_1 \xrightarrow{u_1} Y' \xrightarrow{v_1} Z \xrightarrow{w_1} X_1[1]$ をとる。$v_1$ は retraction ではないから

$$
\begin{array}{ccccccc}
  X &\to& Y &\to& Z &\to& X[1] \\
  && \uparrow && \parallel && \\
  X_1 &\to& Y' &\to& Z &\xrightarrow{w_1}& X_1[1] \\
  &&&& \parallel && \uparrow{\scriptsize{p_1[1]}} \\
  X &\to& Y &\to& Z &\to& X[1]
\end{array}
$$

延長すれば

$$
\begin{array}{ccccccc}
  X &\to& Y &\to& Z &\to& X[1] \\
  \uparrow{\scriptsize{f}} && \uparrow{\scriptsize{g}} && \parallel && \uparrow{\scriptsize{f[1]}} \\
  X_1 &\to& Y' &\to& Z &\xrightarrow{w_1}& X_1[1] \\
  \uparrow{\scriptsize{p_1}} && \uparrow{\scriptsize{g'}}　&& \parallel && \uparrow{\scriptsize{p_1[1]}} \\
  X &\to& Y &\to& Z &\to& X[1]
\end{array}
$$

$v = vgg'$ だから、$gg'$ は同型。よって、$fp_1$ も同型であり、$X_2 = 0$

# 中山関手

$k$: 体
$A$: 有限次元 $k$ 代数

$D \coloneqq \mathrm{Hom}_k(-, k): A\text{--}\mathrm{mod} \to \mathrm{mod}\text{--}A$
$\mathrm{Hom}_k(-, k): \mathrm{mod}\text{--}A \to A\text{--}\mathrm{mod}$ も $D$ で表す

[Lem]
$D$ は射影加群を単射加群に写す

$P$ を射影的 $A$ 加群とする。$\mathrm{Hom}_A(-, \mathrm{Hom}_k(P, k)) \simeq \mathrm{Hom}_k(- \otimes_A P, k)$ が完全関手なことから従う

[Lem]
$D^2: A\text{--}\mathrm{mod} \to A\text{--}\mathrm{mod}$ は $\mathrm{id}_{A\text{--}\mathrm{mod}}$ と自然同型

$M \in A\text{--}\mathrm{mod}$ とする。$M \ni x \xmapsto{\sim} (\varphi \mapsto \varphi(x)) \in D^2(M)$

[Lem]
$A$ 加群 $I$ に対して、$I$ が有限単射加群 $\Leftrightarrow$ $D(A)^n$ の直和因子

$\Rightarrow$ を示す。全射 $A_A^n \to D(I)$ をとる。$I \simeq D^2(I) \to D(A)^n$ は単射。$I$ は単射的だから、$I$ は $D(A)^n$ の直和因子

[Lem]
$D$ は有限単射加群を有限射影加群に写す

$D^2(A) = A$ が有限射影加群になることから従う

$\nu \coloneqq D(\mathrm{Hom}_A(-, A)): A\text{--}\mathrm{mod} \to A\text{--}\mathrm{mod}$
$\mathrm{Hom}_A(M, A)$ は $fa \coloneqq f(\cdot)a$ で右 $A$ 加群とみなす

[Lem]
$\nu$ は有限射影加群を有限単射加群に写す

$\nu(A) = D(A)$ が有限単射加群になることから従う

$\nu^{-1} \coloneqq \mathrm{Hom}_A(D(A), -): A\text{--}\mathrm{mod} \to A\text{--}\mathrm{mod}$

[Lem]
$\nu^{-1}$ は有限単射加群を有限射影加群に写す

$\nu^{-1}(D(A)) = \mathrm{Hom}_A(D(A), \mathrm{Hom}_k(A, k)) \simeq \mathrm{Hom}_k(A \otimes_A D(A), k) = D^2(A) \simeq A$ が有限射影加群になることから従う

[Lem]
$t_M: D(A) \otimes_A M \ni \varphi \otimes x \mapsto (u \mapsto \varphi(u(x))) \in D(\mathrm{Hom}_A(M, A)) = \nu(M)$ は自然同型

$t_M$ が同型になることを示す。$t_R$ は同型。よって、$t_{R^n}$ も同型。$M \in A\text{--}\mathrm{mod}$ とする。完全列 $A^n \to A^m \to M \to 0$ が存在する

$$
\begin{array}{ccccccc}
  D(A)^n &\to& D(A)^m &\to& D(A) \otimes_A M &\to& 0 \\
  \parallel && \parallel && \downarrow{\scriptsize{t_M}} && \\
  D(A)^n &\to& D(A)^m &\to& \nu(M) &\to& 0
\end{array}
$$

よって、$t_M$ は同型

[Lem]
$M, N \in A\text{--}\mathrm{mod}$ に対して

$$
\mathrm{Hom}_A(\nu(M), N) \simeq \mathrm{Hom}_A(M, \nu^{-1}(N))
$$

$$
\begin{aligned}
  \mathrm{Hom}_A(\nu(M), N) &\simeq \mathrm{Hom}_A(D(A) \otimes_A M, N) \\
  &\simeq \mathrm{Hom}_A(M, \mathrm{Hom}_A(D(A), N)) \\
  &\simeq \mathrm{Hom}_A(M, \nu^{-1}(N))
\end{aligned}
$$

[Prop]
自然変換

$$
\begin{aligned}
  &\eta_M: M \ni \\
  &\qquad x \mapsto (\varphi \mapsto (u \mapsto \varphi(u(x)))) \\
  &\in \mathrm{Hom}_A(D(A), D(\mathrm{Hom}_A(M, A))) = \nu^{-1}(\nu(M))
\end{aligned}
$$

$$
\begin{aligned}
  &\varepsilon_M: \nu(\nu^{-1}(M)) = D(A) \otimes_A \mathrm{Hom}_A(D(A), M) \ni \\
  &\qquad \varphi \otimes f \mapsto f(\varphi) \\
  &\in M
\end{aligned}
$$

があるが、有限射影加群 $P$ に対して

$$
\eta_P: P \xrightarrow{\sim} \nu^{-1}(\nu(P))
$$

また、有限単射加群 $I$ に対して

$$
\varepsilon_I: \nu(\nu^{-1}(I)) \xrightarrow{\sim} I
$$

$\nu^{-1}(\nu(A)) \simeq \nu^{-1}(D(A)) \simeq A$, $\nu(\nu^{-1}(D(A))) \simeq \nu(A) \simeq D(A)$ から従う

# 中山同型

$A\text{--}\mathrm{mod} \times (A\text{--}\mathrm{mod})^\mathrm{op} \to k\text{--}\mathrm{mod}$ の自然変換

$$
\alpha: D(\mathrm{Hom}_A(N, M)) \to \mathrm{Hom}_k(\mathrm{Hom}_A(N, A) \otimes_A M, k) \simeq \mathrm{Hom}_A(M, \nu(N))
$$

を

$$
\alpha_{N, M}(\varphi)(u \otimes m) \coloneqq \varphi(n \mapsto u(n)m)
$$

で定義する。有限射影加群 $P$ と $M \in A\text{--}\mathrm{mod}$ に対して、$\alpha_{P, M}$ は同型

$\alpha_{A, M}: D(M) \to D(M)$ が同型なことから従う

# $K^b(R)$ 内での射影分解

$R$: 単位的環
$d \coloneqq \mathrm{gl. dim} R < \infty$
$M \in K^b(R)$ に対して、射影加群からなる $P \in K^b(R)$ と擬同型 $P \to M$ が存在する

$M^n = 0 \ (n < a \text{ or } b < n)$ とする。$Q^n = 0 \ (b < n)$ を満たす $Q \in K^-(R)$ と擬同型 $Q \to M$ が存在する

$$
P \coloneqq \mathrm{smt}^{\ge a - d}(Q) = (\cdots \to 0 \to \mathrm{Coker}(Q^{a - d - 1} \to Q^{a - d}) \to Q^{a - d + 1} \to \cdots)
$$

とする。$P \to X$ が誘導され、擬同型。あとは、$P^{a - d}$ が射影的なことを示せば良い。完全列

$$
0 \to P^{a - d} \to Q^{a - d + 1} \to \cdots \to Q^a \to C \to 0
$$

がある。射影分解を補って

$$
\begin{array}{ccccccc}
  & 0 &&&& 0 & \\
  && \searrow && \nearrow && \\
  &&& P^{a - d} &&& \\
  && \nearrow && \searrow && \\
  \tilde{Q}^{a - d - 2} \to \tilde{Q}^{a - d - 1} \to & \tilde{Q}^{a - d} && \to && \tilde{Q}^{a - d + 1} & \to \cdots \to \tilde{Q}^a \to C \to 0
\end{array}
$$

任意の $N$ に対して

$$
\begin{aligned}
  \mathrm{Ext}^1(P^{a - d}, N) &= H^{-1}(\mathrm{Hom}_R(\tilde{Q}_{a - d + \cdot}, N)) \\
  &= H^{-d - 1}(\mathrm{Hom}_R(\tilde{Q}_{a + \cdot}, N)) \\
  &= \mathrm{Ext}^{d + 1}(C, N) \\
  &= 0
\end{aligned}
$$

よって、$P^{a - d}$ は射影加群

$P$ は $P^n = 0 \ (n < a - d \text{ or } b < n)$ を満たす

# 三角圏の反対圏

$C$: 三角圏

加法圏 $C^\mathrm{op}$ には標準的な三角圏の構造が入る。シフト関手を $T_{C^\mathrm{op}} \coloneqq (T_C^{-1})^\mathrm{op}: C^\mathrm{op} \to C^\mathrm{op}$ とし、$C$ の特三角 $X \xrightarrow{u} Y \xrightarrow{v} Z \xrightarrow{w} X[1]$ (回転すると、$Z[-1] \xrightarrow{-w[-1]} X \xrightarrow{u} Y  \xrightarrow{v} Z$) で

$$
Z^\mathrm{op} \xrightarrow{v^\mathrm{op}} Y^\mathrm{op} \xrightarrow{u^\mathrm{op}} X^\mathrm{op} \xrightarrow{-(w[-1])^\mathrm{op}} Z^\mathrm{op}[1] = (Z[-1])^\mathrm{op}
$$

と表せる三角を $C^\mathrm{op}$ の特三角と定義すれば良い

# 関手の整理

$k$: 体
$A$: 有限次元 $k$ 代数

${}_A\mathcal{P} \subset A\text{--}\mathrm{mod}$: 有限射影加群のなす充満 $k$ 線形部分圏
${}_A\mathcal{I} \subset A\text{--}\mathrm{mod}$: 有限単射加群のなす充満 $k$ 線形部分圏

$\nu: {}_A\mathcal{P} \ni P \xmapsto{\sim} D(\mathrm{Hom}_A(P, A)) \in {}_A\mathcal{I}$: $k$ 線形圏の同値
$\alpha_{P, M}: D(\mathrm{Hom}_A(P, M)) \to \mathrm{Hom}_A(M, \nu(P))$: $k$ 線形双関手 ${}_A\mathcal{P} \times (A\text{--}\mathrm{mod})^\mathrm{op} \to k\text{--}\mathrm{mod}$ の自然同型

まず、$D: ({}_A\mathcal{P})^\mathrm{op} \xrightarrow{\sim} \mathcal{I}_A$ は $D: C^b({}_A\mathcal{P})^{\mathrm{op}} \ni P \xmapsto{\sim} \mathrm{Hom}_k^\cdot(P, k) \in C^b(\mathcal{I}_A)$ を誘導する。$\mathrm{Hom}_k^\cdot(P, k)$ の微分は

$$
(d\varphi)(x) \coloneqq -(-1)^{|\varphi|}\varphi(dx) \quad (\varphi \in \mathrm{Hom}_k^\cdot(P, k))
$$

なことに注意。$D: K^b({}_A\mathcal{P})^{\mathrm{op}} \ni P \xmapsto{\sim} \mathrm{Hom}_k^\cdot(P, k) \in K^b(\mathcal{I}_A)$ も誘導されるが、$DT^{-1} \xrightarrow{\sim} TD$ を $\mathrm{Hom}^n_k(P[-1], k) = \mathrm{Hom}_k(P^{-n - 1}, k) \xrightarrow{(-1)^n} \mathrm{Hom}_k(P^{-n - 1}, k) = (\mathrm{Hom}^\cdot_k(P, k)[1])^n$ で定義すれば、$k$ 線形三角圏の同値になる

$\nu$ から $\nu: C^b({}_A\mathcal{P}) \ni P \xmapsto{\sim} \mathrm{Hom}_k^\cdot(\mathrm{Hom}_A^\cdot(P, A), k) \in C^b({}_A\mathcal{I})$ が誘導される。さらに、$k$ 線形三角圏の同値 $\nu: K^b({}_A\mathcal{P}) \ni P \xmapsto{\sim} \mathrm{Hom}_k^\cdot(\mathrm{Hom}_A^\cdot(P, A), k) \in K^b({}_A\mathcal{I})$ が誘導される

$\alpha$ から $k$ 双線形関手 $C^b({}_A\mathcal{P}) \times C^b(A\text{--}\mathrm{mod})^\mathrm{op} \to C^b(k\text{--}\mathrm{mod})$ の自然同型 $\alpha_{P, M}: D(\mathrm{Hom}_A^\cdot(P, M)) \xrightarrow{\sim} \mathrm{Hom}_A^\cdot(M, \nu(P))$ が誘導される。$H^0$ をとれば、$k$ 双線形関手 $K^b({}_A\mathcal{P}) \times K^b(A\text{--}\mathrm{mod})^\mathrm{op} \to k\text{--}\mathrm{mod}$ の自然同型 $\alpha_{P, M}: D(\mathrm{Hom}_{K^b(A\text{--}\mathrm{mod})}(P, M)) \xrightarrow{\sim} \mathrm{Hom}_{K^b(A\text{--}\mathrm{mod})}(M, \nu(P))$ が誘導される

以降、$\mathrm{gl. dim} A < \infty$ とする

$$
K^b({}_A\mathcal{P}) \xrightarrow{\sim} D^b(A\text{--}\mathrm{mod}) \xleftarrow{\sim} K^b({}_A\mathcal{I})
$$

よって、$k$ 線形三角圏の同値

$$
\nu: D^b(A\text{--}\mathrm{mod}) \xrightarrow{\sim} D^b(A\text{--}\mathrm{mod})
$$

と $k$ 双線形関手 $D^b(A\text{--}\mathrm{mod}) \times D^b(A\text{--}\mathrm{mod})^\mathrm{op} \to k\text{--}\mathrm{mod}$ の自然同型

$$
\alpha_{P, M}: D(\mathrm{Hom}_{D^b(A\text{--}\mathrm{mod})}(P, M)) \xrightarrow{\sim} \mathrm{Hom}_{D^b(A\text{--}\mathrm{mod})}(M, \nu(P))
$$

が誘導される

# $D^b(A\text{--}\mathrm{mod})$ が AR 三角を持つこと

$k$: 体
$A$: $\mathrm{gl. dim} A < \infty$ な有限次元 $k$ 代数

$$
\nu: D^b(A\text{--}\mathrm{mod}) \xrightarrow{\sim} D^b(A\text{--}\mathrm{mod})
$$

と

$$
\alpha_{P, M}: D(\mathrm{Hom}_{D^b(A\text{--}\mathrm{mod})}(P, M)) \xrightarrow{\sim} \mathrm{Hom}_{D^b(A\text{--}\mathrm{mod})}(M, \nu(P))
$$

があった

[Thm]
$\mathrm{D}^b(A\text{--}\mathrm{mod})$ は AR 三角を持つ

$P \in D^b(A\text{--}\mathrm{mod})$ は直既約とする。$\mathrm{End}_{D^b(A\text{--}\mathrm{mod})}(P)$ は局所環だが、$\varphi \in D(\mathrm{End}_{D^b(A\text{--}\mathrm{mod})}(P)) \setminus \{0\}$ を極大イデアル上で消えるように取る。$\alpha_{P, P}(\varphi): P \to \nu(P)$ は $0$ でない。$D^b(A\text{--}\mathrm{mod})$ の射 $f: W \to P$ は retraction でないとする。任意の $g: P \to W$ に対して、$f \circ g$ は同型でないから $\mathrm{End}_{D^b(A\text{--}\mathrm{mod})}(P)$ の極大イデアルに入る。$\alpha$ の自然性から $\alpha_{P, P}(\varphi) \circ f = \alpha_{P, W}(g \mapsto \varphi(f \circ g)) = 0$。よって、特三角

$$
\nu(P)[-1] \to C \to P \xrightarrow{\alpha_{P, P}(\varphi)} \nu(P)
$$

は AR 三角

# Basic ring

左 Artin 環 $R$ に対して、$R$ が basic とは、PIM への分解 ${}_RR = \bigoplus_i P_i$ において、$P_i$ が互いに同型でないことをいう

左 Artin 環 $R$ に対して、$R$ が basic なことと $R / J(R)$ が斜体の直積に同型なことは同値

$R = \bigoplus_i P_i = \bigoplus_i Re_i$ と PIM に分解する。$\bar{R} \coloneqq R / J(R)$ とする。$S_i \coloneqq P_i / J(R)P_i = \bar{R}\bar{e}_i$ は $P_i$ に対応する単純加群であり、$P_i \simeq P_j \Leftrightarrow S_i \simeq S_j$。${}_{\bar{R}}\bar{R} = \bigoplus_i S_i = \bar{R}\bar{e}_i$。さらに、Abel 群として $\bar{R} = \bigoplus_{i, j} \bar{e}_iR\bar{e}_j$ と分解する

$$
\mathrm{Hom}_{\bar{R}}(S_i, S_j) = \mathrm{Hom}_{\bar{R}}(\bar{R}\bar{e}_i, \bar{R}\bar{e}_j) = \bar{e}_i\bar{R}\bar{e}_j
$$

$\Rightarrow$
$P_i$ たちは互いに同型でないから、$S_i$ たちも互いに同型でない。よって、$\bar{e}_i\bar{R}\bar{e}_j = 0 \ (i \ne j)$ であり、環として

$$
\bar{R} = \prod_i \bar{e}_i\bar{R}\bar{e}_i
$$

と分解する。$\bar{e}_i\bar{R}\bar{e}_i = \mathrm{End}_{\bar{R}}(S_i)$ は斜体

$\Leftarrow$
$\bar{R}$ の単純加群たちが同型でないことから従う

体 $k$ 上の有限次元代数 $A$ に対して、$A$ が split basic $\Leftrightarrow$ $A / J(A) \simeq k^n$

$R$: 左 Artin 環
(左 Artin な) basic ring $S$ と圏同値 $R\text{--}\mathrm{Mod} \simeq S\text{--}\mathrm{Mod}$ が存在する

$R = \bigoplus_i Re_i$ を PIM への分解とする。左 $R$ 加群 $Re_i$ たちの同型類の完全代表系 $Re_{i_j}$ を選ぶ。$e \coloneqq \sum_j e_{i_j}$ とする

$$
\begin{aligned}
  F &\coloneqq eR \otimes_R -: R\text{--}\mathrm{Mod} \to eRe\text{--}\mathrm{Mod} \\
  G &\coloneqq Re \otimes_{eRe} -: eRe\text{--}\mathrm{Mod} \to R\text{--}\mathrm{Mod}
\end{aligned}
$$

が互いに逆関手なことを示す。両側 $R$ 加群の射 $\mu: Re \otimes_{eRe} eR \to R$ と両側 $eRe$ 加群の射 $\nu: eR \otimes_R Re \to eRe$ が同型なことを示せば良い。まず、$\nu$ に関しては、$eRe \ni x \mapsto x \otimes e = e \otimes x \in eR \otimes_R Re$ が逆写像になる。次に、$\mu$ が同型を示す。まず、$1 \in ReR$ を示す。各 $i_0$ に対して、$e_{i_0} \in ReR$ を示せば良い。$j_0$ と同型 $\varphi: Re_{i_0} \xrightarrow{\sim} Re_{j_0}$ が存在する

$$
e_{i_0} = \varphi^{-1}(\varphi(e_{i_0})) = \varphi^{-1}(r e_{i_{j_0}} e_{i_{j_0}}) = r e_{i_{j_0}} \varphi^{-1}(e_{i_{j_0}}) \in R e_{i_{j_0}} R \subset ReR
$$

よって、$1 \in ReR$。分解 $1 = \sum_k r_k e s_k$ を固定する。$R \ni x \mapsto \sum_k x r_k e \otimes e s_k = \sum_k r_k e \otimes e s_k x \in Re \otimes_{eRe} eR$ が逆写像になる。等号だけ示しておく

$$
\begin{aligned}
  \sum_k x r_k e \otimes e s_k &= \sum_{k, l} r_l e s_l x r_k e \otimes e s_k \\
  &= \sum_{k, l} r_l e \otimes e s_l x r_k e s_k \\
  &= \sum_{k, l} r_l e \otimes e s_l x
\end{aligned}
$$

最後に $eRe$ が basic なことを示す。${}_{eRe}eRe = \bigoplus_j eRe_{i_j}$ は PIM への分解。$F(eRe_{i_j}) = Re_{i_j}$ だから、$eRe_{i_j}$ たちは互いに同型でない

# 単位元の直交する原始的冪等元への分解の持ち上げ

$R$: 環
$I \subset R$: 冪零な両側イデアル
$\bar{1} = \bar{e}_1 + \cdots + \bar{e}_n$ を $R / I$ 内での単位元の直交する原始的冪等元への分解とする。$\bar{e}_i$ の持ち上げ $e_i \in R$ で、$1 = e_1 + \cdots + e_n$ が $R$ 内での単位元の直交する原始的冪等元への分解になるものが存在する

$n$ に関する帰納法を使う。$n = 0$ の場合は、$I = R$ だから、$I$ が冪零なことから $R = 0$。$n \ge 0$ で成り立つとする。$\bar{e}_1$ の冪等元 $e_1 \in R$ への持ち上げが存在する。$e \coloneqq 1 - e_1$ とする。$eIe \subset eRe$ は冪零で $eRe / eIe = \bar{e}(R / I)\bar{e}$ だから、持ち上げ $e_2, \dots, e_n \in eRe$ で $e = e_2 + \cdots + e_n$ が直交する冪等元への分解になるものが存在する。よって、$1 = e_1 + \cdots + e_n$ も直交する冪等元への分解。あとは、$e_i$ が原始的なことを示せば良い。$e_i = p + q$ と直交する冪等元に分解したとする。$p \in I$ or $q \in I$ が成り立つ。$I$ は冪零だから、$p = 0$ or $q = 0$ が成り立つ

# Quiver

Quiver とは、有向グラフのこと。つまり、集合 $Q_0, Q_1$ と写像 $s: Q_1 \to Q_0$, $e: Q_1 \to Q_0$ の組のこと。Quiver $Q$ が有限とは、$Q_0, Q_1$ が有限集合になっていることをいう

$k$: 体

Quiver $Q$ に対して、単位元を持つとは限らない $k$ 代数 $kQ$ を以下で定義する。$k$ 線形空間としては $Q$ のパス全体で生成される $k$ 線形空間とし、積をパスの結合で定義する。ただし、結合できないパスの積は $0$ とする

$Q_0$ が有限集合なら、$kQ$ は単位的

$kQ$ が有限次元 $\Leftrightarrow$ $Q$ が有限かつサイクルを持たない

$R_Q \subset kQ$ を、長さ $1$ 以上のパスたちが張る部分空間とする。$R_Q$ は両側イデアル

両側イデアル $I \subset kQ$ が admissible とは、ある $N$ が存在して $R_Q^N \subset I \subset R_Q^2$ が成り立つことをいう

Finite quiver $Q$ と admissible ideal $R_Q^N \subset I \subset R_Q^2$ に対して、$kQ / I$ は有限次元かつ split basic

$kQ / I$ は長さ $N - 1$ 以下のパスで張られるから、有限次元。あとは、split basic なことを示せば良い。まず、$J(kQ / I) = R_Q / I$ を示す。$R_Q / I$ は冪零だから、$J(kQ / I) \supset R_Q / I$。一方、$(kQ / I) / (R_Q / I) \simeq kQ / R_Q \simeq k^{Q_0}$ は半単純だから、$J(kQ / I) \subset R_Q / I$。Split basic なことも明らか

$A$: split basic な有限次元 $k$ 代数
Finite quiver $Q$ と admissible ideal $R_Q^N \subset I \subset R_Q^2$ が存在して、$A \simeq kQ / I$

${}_AA = \bigoplus_{i = 1}^n Ae_i$ を PIM への分解とする。$J \coloneqq J(A)$ とする。$A$ は basic だから

$$
A / J = \prod_i \bar{e}_i(A / J)\bar{e}_i \simeq \prod_i (e_iAe_i / e_iJe_i)
$$

$A$ は split だから、$e_iAe_i / e_iJe_i \simeq k$。よって、$A = \bigoplus_i ke_i \oplus J$。$k$ 線形空間としての分解

$$
J / J^2 = \bigoplus_{i, j} \bar{e}_i(J / J^2)\bar{e}_j = \bigoplus_{i, j} e_iJe_j / e_iJ^2e_j
$$

がある。各 $i, j$ に対して、$f^{ij}_1, \dots, f^{ij}_{m_{ij}} \in e_iJe_j$ を $k$ 線形空間 $e_iJe_j / e_iJ^2e_j$ の基底に落ちるように固定する。$x_1, \dots, x_n$ を頂点とし、$x_i$ から $x_j$ に $m_{ij}$ 本の辺 $\alpha^{ij}_1, \dots, \alpha^{ij}_{m_{ij}}$ を生やした quiver を $Q$ とする。単位的 $k$ 代数の射 $\varphi: kQ \to A$ を $\varphi(x_i) = e_i$, $\varphi(\alpha^{ij}_l) \coloneqq f^{ij}_l$ となるように定義できる。

まず、$\varphi$ が全射を示す。$J \subset \mathrm{Im}\varphi$ を示せば良い。$B \coloneqq \bigoplus_{i, j, l} kf^{ij}_l$ とすると、$J = B \oplus J^2$。帰納的に $J^r = B^r + J^{r + 1} \ (r \ge 1)$ を示す。$r \ge 1$ で成り立つとすると

$$
\begin{aligned}
  J^{r + 1} &\subset (B^r + J^{r + 1})(B + J^2) \\
  &\subset B^{r + 1} + B^rJ^2 + J^{r + 1}B + J^{r + 3} \\
  &\subset B^{r + 1} + J^rJ^2 + J^{r + 1}J + J^{r + 3} \\
  &\subset B^{r + 1} + J^{r + 2}
\end{aligned}
$$

$J^N = 0$ とすると

$$
J \subset B + B^2 + \cdots + B^{N - 1} \subset \mathrm{Im}\varphi
$$

あとは、$\mathrm{Ker}\varphi$ が admissible なことを示せば良い。まず、$\varphi(R_Q^N) = \varphi(R_Q)^N \subset J^N = 0$ だから $R_Q^N \subset \mathrm{Ker}\varphi$。$y \in \mathrm{Ker}\varphi$ とする

$$
y = \sum_i c_i x_i + \sum_{i, j, l} d^{ij}_l \alpha^{ij}_l + y' \quad (c_i, d^{ij}_l \in k, y \in R_Q^2)
$$

と表示して $\varphi$ を適用すると

$$
\sum_i c_i e_i + \sum_{i, j, l} d^{ij}_l f^{ij}_l + \varphi(y') = 0
$$

$\varphi(y') \in J^2$ だから $\mod J$ で見ると $c_i = 0$ であり、さらに $\mod J^2$ で見ると、$d^{ij}_l = 0$

# $(Q, I)$ の表現

$k$: 体
$Q$: quiver
$I \subset kQ$: イデアル

$Q$ の $k$ 上の表現とは、各頂点 $x \in Q_0$ に $k$ 線形空間 $M_x$ を対応させ、各辺 $\alpha \in Q_1$ に $k$ 線形写像 $\varphi_\alpha: M_{s(\alpha)} \to M_{e(\alpha)}$ を対応させたもの

$(M_x, \varphi_\alpha), (M'_x, \varphi'_\alpha)$: $Q$ の $k$ 上の表現
$(M_x, \varphi_\alpha)$ から $(M'_x, \varphi'_\alpha)$ への射とは、各頂点 $x \in Q$ に $k$ 線形写像 $f_x: M_x \to M'_x$ が対応して、各辺 $\alpha \in Q_1$ に対して

$$
\begin{array}{ccc}
  M_{s(\alpha)} &\xrightarrow{f_{s(\alpha)}}& M'_{s(\alpha)} \\
  \downarrow{\scriptsize{\varphi_\alpha}} && \downarrow{\scriptsize{\varphi'_\alpha}} \\
  M_{e(\alpha)} &\xrightarrow{f_{e(\alpha)}}& M'_{e(\alpha)}
\end{array}
$$

が可換になるもの

$I = \bigoplus_{x, y \in Q_0} xIy$ と分解する

$(Q, I)$ の $k$ 上の表現とは、$Q$ の $k$ 上の表現 $(M_x, \varphi_\alpha)$ であって、任意の $x, y \in Q_0$ と $\rho \in xIy$ に対して、$\rho$ から定まる $k$ 線形写像 $\varphi_\rho: M_x \to M_y$ が $0$ になるものをいう

(単位元を持つとは限らない) 右 $kQ$ 加群 $M$ に対して、以下の同値な条件を課す
(1) $M \cdot kQ = M$
(2) $M = \bigoplus_{x \in Q_0} Mx$

$\mathrm{Mod}\text{--}kQ \simeq \mathrm{Rep}_k(Q)$

まず、$M$ を右 $kQ$ 加群とする。$x \in Q_0$ に対して、$M_x \coloneqq Mx$ とし、$\alpha \in Q_1$ に対して、$\varphi_\alpha \coloneqq \cdot \alpha: M_{s(\alpha)} \to M_{e(\alpha)}$ とすれば、$Q$ の表現 $(M_x, \varphi_\alpha)$ が定まる
逆に、$(M_x, \varphi_\alpha)$ を $Q$ の表現とする。$M \coloneqq \bigoplus_{x \in Q_0} M_x$ とし、$\varphi: kQ \to \mathrm{End}_k(M)$ を $\varphi(x) = i_x \circ p_x \ (x \in Q_0)$, $\varphi(\alpha) \coloneqq i_{e(\alpha)} \circ \varphi_\alpha \circ p_{s(\alpha)} \ (\alpha \in Q_1)$ で定めれば、$kQ$ 加群が定まる

$\mathrm{Mod}\text{--}(kQ / I) \simeq \mathrm{Rep}_k(Q, I)$

$\mathrm{Mod}\text{--}(kQ / I)$ と $I$ が $0$ で作用する右 $kQ$ 加群たちがなす $\mathrm{Mod}\text{--}kQ$ の充満部分圏が一致することから従う

# 遺伝環の特徴付け

https://zenn.dev/ryoaq/books/mathematical-notes/viewer/math9#%E9%81%BA%E4%BC%9D%E7%92%B0

$R$ は左遺伝環 $\Leftrightarrow$ $\mathrm{gl. dim} R \le 1$

$\Rightarrow$ は容易。$\Leftarrow$ を示す。$P$ を射影加群とし、$K \subset P$ とする。$0 \to K \to P \to P / K \to 0$ の $\mathrm{Hom}(-, N)$ に関する長完全列から、$\mathrm{Ext}^1(K, N) \simeq \mathrm{Ext}^2(P / K, N) = 0$。よって、$K$ は射影的

# $kQ$ と遺伝環

$k$: 体
$Q$: quiver

有限次元の $kQ$ に対して、$kQ$ は左遺伝的

$1 = \sum_{x \in Q_0} x$ は単位元の直交する原始的冪等元への分解。よって

$$
kQ = \bigoplus_{x \in Q_0} kQ \cdot x \eqqcolon \bigoplus_{x \in Q_0} P_x
$$

は PIM への分解。$P_x$ に対応する単純加群を $S_x$ とする。$\mathrm{proj. dim} S_x \le 1$ を示せば良い

$$
0 \to J(kQ)P_x = R_QP_x \to P_x \to S_x \to 0
$$

は完全だから、$R_QP_x$ が射影的なことを示せば良い。$R_QP_x \simeq \bigoplus_{\alpha \in Q_1, e(\alpha) = x} P_{s(\alpha)}$ から従う

$A$: 左遺伝的かつ split basic な有限次元 $k$ 代数
Finite quiver $Q$ が存在して、$A \simeq kQ$。もちろん、$Q$ はサイクルを持たない

Finite quiver $Q$ と admissible ideal $R_Q^N \subset I \subset R_Q^2$ が存在して、$A \simeq kQ / I$ と表せる。$I = 0$ を示せば良い。$J \coloneqq J(kQ / I) = R_Q / I$ とし、$P_x \coloneqq (kQ / I) \cdot \bar{x}$ とする

$$
f_x: Q_x \coloneqq \bigoplus_{\alpha \in Q_1, e(\alpha) = x} P_{s(\alpha)} \twoheadrightarrow JP_x
$$

がある。$f_x$ が同型になることを示す。$I \subset R_Q^2$ から、$\mathrm{Ker}f_x \subset JQ$ がわかる。$kQ / I$ は遺伝的だから、$JP_x \subset P_x$ は射影的。よって、$f_x$ は section $s_x: JP_x \to Q$ を持ち、$Q = s_x(JP_x) \oplus \mathrm{Ker}f_x$。$Q / s_x(JP_x) = J(Q / s_x(JP_x))$ だから、中山の補題から、$s_x$ は全射。よって、$f_x$ は単射。あとは、$I \subset R_Q^n \ (n \ge 2)$ を帰納的に示す。$n \ge 2$ で成り立つとする。$\rho \in Ix$ に対して、$\rho \in R_Q^{n + 1}$ を示せば良い。$\rho \in Ix \subset R_Qx$ だから

$$
\rho = \sum_{\alpha \in Q_1, e(\alpha) = x} u_\alpha \alpha \quad (u_\alpha \in kQ \cdot s(\alpha))
$$

と表せる。$f_x((\bar{u}_\alpha)_\alpha) = \bar{\rho} = 0$ だから、$\bar{u}_\alpha = 0$。よって、$u_\alpha \in I \subset R_Q^n$

# 遺伝環の導来圏の直既約対象

$k$: 体
$A$: 左遺伝的な有限次元 $k$ 代数

[Prop]
$X \in D^b(A\text{--}\mathrm{mod})$ が直既約 $\Leftrightarrow$ 直既約な $X_0 \in A\text{--}\mathrm{mod}$ と $n \in \mathbb{Z}$ が存在して、$X \simeq X_0[n]$ が成り立つ

$\Leftarrow$ $A\text{--}\mathrm{mod}$ とコホモロジーが $0$ 次に集中した複体がなす $D^b(A\text{--}\mathrm{mod})$ の充満部分圏が一致することから従う

$\Rightarrow$ $X^n = 0 \ (n > 0)$ として良い。$\mathrm{gl. dim} A < \infty$ だから、$X^n$ は射影的として良い。$d_{-1}: X_{-1} \xtwoheadrightarrow{d_{-1}} B_0 \hookrightarrow X_0$ と分解する。$A$ は左遺伝的だから、$B_0$ は射影的で

$$
0 \to Z_{-1} \hookrightarrow X_{-1} \xtwoheadrightarrow{d_{-1}} B_0 \to 0
$$

は分裂する。$X \simeq (\cdots \to X_{-2} \to Z_{-1} \oplus B_0 \to X_0 \to 0 \to \cdots)$ だから

$$
X \simeq (\cdots \to X_{-2} \to Z_{-1} \to 0 \to \cdots) \oplus (\cdots \to 0 \to B_0 \to X_0 \to 0 \to \cdots)
$$

$X$ は $D^b$ 内で直既約だから、前半か後半が $D^b$ 内で消える。前半が消える場合は、$D^b$ 内で $X \simeq (\cdots \to 0 \to B_0 \to X_0 \to 0 \to \cdots) \simeq H^0(X)[0]$。後者が消える場合は、同じ操作を帰納的に続ければ良い

[Prop]
有限次元 $k$ 代数 $A$ が直前の命題の $\Rightarrow$ を満たせば、$A$ は左遺伝的

直既約分解を考えれば、任意の $X \in D^b(A\text{--}\mathrm{mod})$ に対して、$X \simeq H^\cdot(X)$ が成り立つ。ただし、$H^\cdot(X)$ は $0$ 射で複体とみす

左イデアル $I \subset A$ が射影的を示せば良い。有限射影加群からの全射 $f: P \twoheadrightarrow I$ を取る。$X \coloneqq (0 \to \overset{0}{P} \xrightarrow{f} \overset{1}{A} \to 0)$ とする。$D^b$ 内で $X \simeq H^\cdot(X)$。$X$ は $K$-projective だから、$K^b$ 内の擬同型 $X \to H^\cdot(X)$ が存在する。特に、$h: P \to \mathrm{Ker}f$ で $f|_{\mathrm{Ker}f}$ が同型になるものが取れる。よって、$I$ は $P$ の直和因子だから射影的

$X_0 \xrightarrow{f_0} X_1 \xrightarrow{f_1} \cdots \xrightarrow{f_{r - 2}} X_{r - 1} \xrightarrow{f_{r - 1}} X_0 \ (r \ge 1)$ がサイクルとは、$X_i$ が直既約かつ $f_i$ が $0$ でも同型でもないことをいう

$A$: 左遺伝的な有限次元 $k$ 代数
$D^b(A\text{--}\mathrm{mod})$ のサイクル $X_0 \xrightarrow{f_0} X_1 \xrightarrow{f_1} \cdots \xrightarrow{f_{r - 2}} X_{r - 1} \xrightarrow{f_{r - 1}} X_0$ に対して、$n \in \mathbb{Z}$ と直既約な $M_i \in A\text{--}\mathrm{mod}$ が存在して、$X_i \simeq M_i[n]$

直既約な $M_i \in A\text{--}\mathrm{mod}$ と $n_i \in \mathbb{Z}$ が存在して、$X_i \simeq M_i[n_i]$

$$
\begin{aligned}
  0 \ne \mathrm{Hom}_{D^b}(X_i, X_{i + 1}) &\simeq \mathrm{Hom}_{D^b}(M_i[n_i], M_{i + 1}[n_{i + 1}]) \\
  &\simeq \mathrm{Hom}_{D^b}(M_i, M_{i + 1}[n_{i + 1} - n_i]) \\
  &\simeq \mathrm{Ext}^{n_{i + 1} - n_i}(M_i, M_{i + 1})
\end{aligned}
$$

よって、$n_{i + 1} \ge n_i$。$n_0 \le n_1 \le \cdots \le n_{r - 1} \le n_0$ だから $n_i$ たちは一致する

# AR 列

$A$: 体 $k$ 上の有限次元代数

有限 $A$ 加群の圏で考える

完全列 $0 \to X \to Y \xrightarrow{v} Z \to 0$ が AR 列とは、以下の条件を満たすことをいう

(AR1) $X, Z$ が直既約
(AR2) 分裂しない
(AR3) $f: W \to Z$ が retraction でないならば、$g: W \to Y$ が存在して、$f = v \circ g$

$W \in D$

$$
\begin{aligned}
  \mathrm{smt}^{\le k}(W) &= (\cdots \to W^{k - 1} \to \mathrm{Ker}d^k \to 0) \\
  \mathrm{smt}^{\ge k}(W) &= (0 \to \mathrm{Coker}d_{k - 1} \to W^{k + 1} \to \cdots)
\end{aligned}
$$

短完全列 $0 \to \mathrm{smt}^{\le k}(W) \to W \to W / \mathrm{smt}^{\le k}(W) \to 0$ から $D$ の特三角 $\mathrm{smt}^{\le k}(W) \to W \to W / \mathrm{smt}^{\le k}(W) \to \mathrm{smt}^{\le k}(W)[1]$ が誘導される。$W / \mathrm{smt}^{\le k}(W) \to \mathrm{smt}^{\ge k + 1}(W)$ は擬同型だから、$D$ の特三角

$$
\mathrm{smt}^{\le k}(W) \to W \to \mathrm{smt}^{\ge k + 1}(W) \to \mathrm{smt}^{\le k}(W)[1]
$$

がある。$W$ を $\mathrm{smt}^{\le k + 1}(W)$ に取り替えれば、$D$ の特三角

$$
\mathrm{smt}^{\le k}(W) \to \mathrm{smt}^{\le k + 1}(W) \to H^{k + 1}(W)[-k - 1] \to \mathrm{smt}^{\le k}(W)[1]
$$

ができる

[Prop]
$0 \to X \to Y \xrightarrow{v} Z \to 0$ が AR 列で、$\mathrm{inj. dim} X \le 1$ かつ $\mathrm{proj. dim} Z \le 1$ ならば、誘導される特三角 $X \to Y \to Z \xrightarrow{w} X[1]$ は AR 三角

(AR1) 明らか

(AR2) $w = 0$ と仮定する。$\mathrm{Hom}_{D^b}(Z, -)$ を適用すると、$\mathrm{Hom}_A(Z, Y) \to \mathrm{Hom}_A(Z, Z) \to \mathrm{Hom}_{D^b}(Z, X[1])$ は完全だから、$s: Z \to Y$ が存在して、$\mathrm{id}_Z = v \circ s$。よって、元の完全列が分裂して矛盾する

(AR3)
$W \in D^b$ と retraction でない $f: W \to Z$ を取る。$w \circ f = 0$ を示せば良い。特三角 $\mathrm{smt}^{\le -1}(W) \to \mathrm{smt}^{\le 0}(W) \xrightarrow{b} H^0(M) \to \mathrm{smt}^{\le -1}(W)[1]$ に $\mathrm{Hom}_{D^b}(-, Z)$ を適用すると

$$
\mathrm{Hom}_A(H^0(M), Z) \to \mathrm{Hom}_{D^b}(\mathrm{smt}^{\le 0}(W), Z) \to \mathrm{Hom}_{D^b}(\mathrm{smt}^{\le -1}(W), Z)
$$

は完全。$\mathrm{smt}^{\le -1}(W), Z$ は disjoint だから、$\mathrm{smt}^{\le -1}(W)$ を $K$-projective に取り替える議論で、$\mathrm{Hom}_{D^b}(\mathrm{smt}^{\le -1}(W), Z) = 0$。よって、$f_0: H^0(W) \to Z$ が存在して、$f \circ (\mathrm{smt}^{\le 0}(W) \to W) = f_0 \circ b$。$f_0$ が retraction でないことを示す。$s: Z \to H^0(M)$ が存在して、$f_0 \circ s = 1_Z$ だと仮定する。先ほどの特三角に $\mathrm{Hom}_{D^b}(Z, -)$ を適用して

$$
\mathrm{Hom}_{D^b}(Z, \mathrm{smt}^{\le 0}(W)) \to \mathrm{Hom}_A(Z, H^0(M)) \to \mathrm{Hom}_{D^b}(Z, \mathrm{smt}^{\le -1}(W)[1])
$$

は完全。$Z$ の射影分解を考えれば、$\mathrm{Hom}_{D^b}(Z, \mathrm{smt}^{\le -1}(W)[1]) = 0$。よって、$t: Z \to \mathrm{smt}^{\le 0}(W)$ が存在して、$s = b \circ t$。よって、$f \circ (\mathrm{smt}^{\le 0}(W) \to W) \circ t = 1_Z$ だから $f$ が retraction になって矛盾する。よって、$f_0$ は retraction ではなく、$g: H^0(W) \to Y$ が存在して、$f_0 = v \circ g$。よって

$$
w \circ f \circ (\mathrm{smt}^{\le 0}(W) \to W) = w \circ f_0 \circ b = w \circ v \circ g \circ b = 0
$$

最後に、特三角 $\mathrm{smt}^{\le 0}(W) \to W \to \mathrm{smt}^{\ge 1}(W) \to \mathrm{smt}^{\le 0}(W)[1]$ に $\mathrm{Hom}_{D^b}(-, X[1])$ を適用すると

$$
\mathrm{Hom}_{D^b}(\mathrm{smt}^{\ge 1}(W), X[1]) \to \mathrm{Hom}_{D^b}(W, X[1]) \to \mathrm{Hom}_{D^b}(\mathrm{smt}^{\le 0}(W), X[1])
$$

は完全だが、最左辺は $X$ の単射分解を考えれば $0$。よって、$w \circ f = 0$

# 既約射

$C$: Krull-Schmidt 圏

$\mathrm{Irr}_C(X, Y) \coloneqq \mathrm{rad}_C(X, Y) / \mathrm{rad}_C^2(X, Y)$

$X$: 直既約
$u = \begin{pmatrix} u_1 \\ u_2 \end{pmatrix}: X \to Y_1 \oplus Y_2$ は既約とする。$Y_1 \ne 0$ ならば、$u_1$ も既約

$u_1$ が section だと仮定すると、$u$ も section になってしまうので、$u_1$ は section ではない。$u_1$ が retraction だと仮定する。$s: Y_1 \to X$ が存在して、$u_1s = 1_{Y_1}$。$su_1 \in \mathrm{End}_C(X)$ は冪等。よって、$su_1 = 0$ or $su_1 = 1$。後者は $u_1$ が section になって矛盾し、前者は $1_{Y_1} = u_1su_1s = 0$ となって矛盾する。$a: X \to W$ と $b: W \to Y_1$ が存在して、$u_1 = ba$ と表せるとする

$$
u = \begin{pmatrix}
  u_1 \\
  u_2
\end{pmatrix} = \begin{pmatrix}
  b & 0 \\
  0 & 1
\end{pmatrix} \begin{pmatrix}
  a \\
  u_2
\end{pmatrix}: X \to W \oplus Y_2 \to Y_1 \oplus Y_2
$$

と分解できる。まず、$\begin{pmatrix} a \\ u_2 \end{pmatrix}$ が section の場合を考える。$(f, g): W \oplus Y_2 \to X$ が存在して、$fa + gu_2 = 1_X$。$u_2$ は section ではないから、$fa$ は同型。よって、$a$ は section。次に、$\begin{pmatrix} b & 0 \\ 0 & 1 \end{pmatrix}$ が retraction の場合を考える。簡単な計算で $b$ が retraction になることがわかる

$Y$: 直既約
$v = (v_1, v_2): X_1 \oplus X_2 \to Y$ は既約とする。$X_1 \ne 0$ ならば、$v_1$ も既約

$X$: 直既約
$Y = \bigoplus_{i = 1}^r Y_i^{\oplus d_i}$: 直既約分解
$D_i \coloneqq \mathrm{End}_C(Y_i) / \mathrm{rad}_C(Y_i, Y_i)$
$u = (u_{ij})_{1 \le i \le r, 1 \le j \le d_i}: X \to Y$

$u$ が既約 $\Leftrightarrow$ $Y \ne 0$ かつ $u_{ij} \in \mathrm{rad}_C(X, Y_i)$ であり、各 $i$ に対して、$\bar{u}_{i1}, \dots, \bar{u}_{id_i} \in \mathrm{Irr}_C(X, Y_i)$ は左 $D_i$ 線形構造に関して一次独立

[$\Rightarrow$]
$u$ は retraction ではないから、$Y \ne 0$。また、$u \in \mathrm{rad}_C(X, Y)$ だから、$u_{ij} \in \mathrm{rad}_C(X, Y_i)$。ある $i$ が存在して、$\bar{u}_{ij} \in \mathrm{Irr}_C(X, Y_i) \ (1 \le j \le d_i)$ が一次従属だと仮定する。$c_j \in \mathrm{End}_C(Y_i) \ (2 \le j \le d_i)$, $a \in \mathrm{rad}_C(X, W)$, $b \in \mathrm{rad}_C(W, Y_i)$ が存在して

$$
u_{i1} = \sum_{j \ge 2} c_j u_{ij} + ba
$$

が成り立つとして良い。$(i, 1)$ 成分を前に出して $Y = Y_i \oplus Y'$ とし、$u = \begin{pmatrix} u_{i1} \\ u' \end{pmatrix}$ とおく。$c \coloneqq (Y' \to Y_i^{\oplus (d_i - 1)} \xrightarrow{(c_j)} Y_i)$ とすると

$$
u = \begin{pmatrix}
  u_{i1} \\
  u'
\end{pmatrix} = \begin{pmatrix}
  b & c \\
  0 & 1
\end{pmatrix} \begin{pmatrix}
  a \\
  u'
\end{pmatrix}: X \to W \oplus Y' \to Y_i \oplus Y' = Y
$$

まず、$\begin{pmatrix} a \\ u' \end{pmatrix}$ が section だとする。$a \in \mathrm{rad}_C(X, W)$ だから $u'$ は section になる。よって、$u$ も section になって矛盾する。次に、$\begin{pmatrix} b & c \\ 0 & 1 \end{pmatrix}$ が retraction だとする。$b$ も retraction になるが、$b \in \mathrm{rad}_C(W, Y_i)$ に矛盾する

[$\Leftarrow$]
$u \in \mathrm{rad}_C(X, Y)$ だから $u$ は section ではない。$u$ が retraction だと仮定すると、$u_{ij}$ たちは retraction。$Y \ne 0$ だから矛盾する。$a: X \to W$ と $b: W \to Y$ で $u = ba$ と分解したとする。$a$ は section ではないとして、$b$ が retraction になることを示す。$a \in \mathrm{rad}_C(X, W)$。しばらく $i$ を固定する。右 $D_i$ 線形写像

$$
B_i: \mathrm{Hom}_C(Y_i, W) / \mathrm{rad}_C(Y_i, W) \ni \bar{s} \mapsto (\overline{b_{ij}s})_j \in D_i^{d_i}
$$

が全射になることを示す。全射でないと仮定する。$0 \ne (\bar{c}_j)_j \in D_i^{d_i}$ が存在して、任意の $s \in \mathrm{Hom}_C(Y_i, W)$ に対して

$$
\sum_j c_j b_{ij}s \equiv 0 \mod \mathrm{rad}_C(Y_i, Y_i)
$$

$f \coloneqq \sum_j c_j b_{ij}: W \to Y_i$ とすると、任意の $s \in \mathrm{Hom}_C(Y_i, W)$ に対して、$1 - fs$ は可逆。よって、定義から $f \in \mathrm{rad}(W, Y_i)$

$$
\mathrm{rad}_C^2(X, Y_i) \ni fa = \sum_j c_j b_{ij}a = \sum_j c_j u_{ij}
$$

これは $\bar{u}_{ij} \in \mathrm{Irr}_C(X, Y_i)$ が一次独立なことに矛盾する。よって、$B_i$ は全射。$s_{ij} \in \mathrm{Hom}(Y_i, W) \ (1 \le j \le d_i)$ が存在して、$\overline{b_{ij}s_{ij'}} = \delta_{jj'}$。$s_i \coloneqq (s_{ij})_j: Y^{\oplus d_i} \to W$ とすると

$$
(Y \to Y_i^{\oplus d_i}) \circ b \circ s_i \equiv \mathrm{id}_{Y_i^{\oplus d_i}} \mod \mathrm{rad}_C(Y_i^{\oplus d_i}, Y_i^{\oplus d_i})
$$

$i$ を動かして、$s: Y \xrightarrow{(s_1, \dots, s_r)} W$ とすると

$$
b \circ s = 1_Y \mod \mathrm{rad}_C(Y, Y)
$$

よって、$b \circ s$ は可逆であり、$b$ は retraction になる

$X$: 直既約
$Y = \bigoplus_{i = 1}^r Y_i^{\oplus d_i}$: 直既約分解
$D_i \coloneqq \mathrm{End}_C(Y_i) / \mathrm{rad}_C(Y_i, Y_i)$
$u = (u_{ij})_{1 \le i \le r, 1 \le j \le d_i}: X \to Y$

$u$ が source morphism ならば、以下の (1), (2) を満たす

(1) $u_{ij} \in \mathrm{rad}_C(X, Y_i)$ であり、各 $i$ に対して、$\bar{u}_{i1}, \dots, \bar{u}_{id_i} \in \mathrm{Irr}_C(X, Y_i)$ は左 $D_i$ 線形基底
(2) $M$ が直既約かつ $\mathrm{Irr}_C(X, M) \ne 0$ ならば、ある $i$ が存在して $M \simeq Y_i$

さらに、$C$ が source morphism を持てば、(1), (2) を満たす $u$ は source morphism

[$\Rightarrow$]
まず、(1) を示す。$Y = 0$ の場合は明らか。$Y \ne 0$ とする。$u$ は既約だから、各 $i_0$ に対して、$\bar{u}_{i_0j} \ (1 \le j \le d_{i_0})$ が $\mathrm{Irr}_C(X, Y_{i_0})$ を張ることを示せば良い。$f \in \mathrm{rad}(X, Y_{i_0})$ とする。$f$ は section ではないから、$g = (g_{ij}): Y = \bigoplus_i Y_i^{\oplus d_i} \to Y_{i_0}$ が存在して、$f = gu$

$$
f = \sum_{i, j} g_{ij}u_{ij} \equiv \sum_j g_{i_0j}u_{i_0j} \mod \mathrm{rad}_C(X, Y_{i_0})
$$

次に、(2) を示す。$f \in \mathrm{rad}_C(X, M) \setminus \mathrm{rad}_C^2(X, M)$ を取る。$f$ は section ではないから、$g: Y \to M$ が存在して、$f = gu$。$u \in \mathrm{rad}_C(X, Y)$ だから、$g \not\in \mathrm{rad}_C(Y, M)$。よって、$g$ は section であり、ある $i$ が存在して $M \simeq Y_i$

[$\Leftarrow$]
Source morphism $u': X \to Y'$ が存在する。$u \in \mathrm{rad}_C(X, Y)$ だから、$u$ は section ではない。よって、$p: Y' \to Y$ が存在して、$u = pu'$。$p$ は retraction になることを示す。$Y = 0$ の場合は明らか。$Y \ne 0$ の場合は、$u$ が既約になるから、$u'$ が section でないことから従う。よって、$Y' = Y \oplus Z$ かつ $p$ が標準射影に一致するとして良い。$Z = \bigoplus_{i = 1}^r Y_i^{\oplus e_i} \oplus \bigoplus_{j = 1}^s Z_j^{\oplus f_j}$ と直既約分解する。$\{ M \mid M \text{ は直既約}, \mathrm{Irr}_C(X, M) \ne 0 \} / \sim$ の個数を $u, u'$ で考えれば、$r = r + s$。よって、$s = 0$。各 $i$ に対して、$\mathrm{dim}_{D_i} \mathrm{Irr}_C(X, Y_i)$ を $u, u'$ で考えれば、$d_i = d_i + e_i$。よって、$e_i = 0$

# $\Gamma(D^b(A\text{--}\mathrm{mod}))$

$k$: 代数閉体
$A$: $\mathrm{gl. dim} A < \infty$ な有限次元 $k$ 代数

有限 $A$ 加群の圏で考える

頂点を $D^b(A\text{--}\mathrm{mod})$ の直既約対象の同型類とし、$X$ から $Y$ に $\mathrm{dim}_k \mathrm{Irr}_{D^b(A\text{--}\mathrm{mod})}(X, Y)$ 本の arrow を張った quiver を $\Gamma(D^b(A\text{--}\mathrm{mod}))$ と定義する

$X \to Y \to Z \to X[1]$ を AR 三角とし、$Y = \bigoplus_i Y_i^{\oplus d_i}$ を直既約分解とする。$X$ からの arrow は $Y_i$ に向けてしかなく、$Y_i$ への arrow の本数は $d_i$。また、$Z$ への arrow は $Y_i$ からしかなく、$Y_i$ からの arrow の本数は $d_i$。よって、AR 三角たちから、$\Gamma(D^b(A\text{--}\mathrm{mod}))$ がわかる

$\Gamma \coloneqq \Gamma(D^b(A\text{--}\mathrm{mod}))$

Translation と呼ばれる $\tau: \Gamma_0 \to \Gamma_0$ を、$Z$ に対して AR 三角 $X \to Y \to Z \to X[1]$ を取って $\Gamma_0(Z) \coloneqq X$ と定義する。$\tau$ は

- $\tau$ は全単射
- 各 $Z, Y$ に対して、$Z$ から $Y$ への arrow の本数と $\tau(Z)$ から $Y$ への arrow の本数は同じ

を満たす。さらに、各 $Y, Z$ に対して、polarization と呼ばれる全単射 $\sigma_{YZ}: \{ Y \text{ から } Z \text{ への arrow} \} \to \{ \tau(Z) \text{ から } Y \text{ への arrow} \}$ を構成できる。AR 三角 $X \to Y \to Z \to X[1]$ に対して、$Y$ の直既約分解を考えれば良い

$$
\tau(Z) \simeq \nu(Z)[-1] = \mathrm{Hom}_k^\cdot(\mathbf{R}\mathrm{Hom}_A(Z, A), k)[-1] \simeq (D(A) \otimes_A^\mathbf{L} Z)[-1]
$$

# AR 列の性質

$C$: Krull-Schmidt な Abel 圏

$0 \to X \xrightarrow{u} Y \xrightarrow{v} Z \to 0$: AR 列
$f: X \to W$ が section でないならば、$f': Y \to W$ が存在して、$f = f'u$

押し出し $0 \to X \xrightarrow{\begin{pmatrix} f \\ u \end{pmatrix}} W \oplus Y \xrightarrow{(a, -g)} C \to 0$ を取ると

$$
\begin{array}{ccccccccc}
  0 &\to& X &\to& Y &\to& Z &\to& 0 \\
  && \downarrow && \downarrow{\scriptsize{g}} && \parallel && \\
  0 &\to& W &\xrightarrow{a}& C &\xrightarrow{b}& Z &\to& 0
\end{array}
$$

まず、下の完全列が分裂することを示す。分裂しないと仮定すると、$b$ は retraction ではないから、$h: C \to Y$ が存在して、$b = vh$。$s: C \to W$ を、$c \in C$ に対して、$b(c - g(h(c))) = b(c) - v(h(c)) = 0$ だから $s(c) \coloneqq c - g(h(c))$ と定義する。$\begin{pmatrix} s \\ -h \end{pmatrix}: C \to W \oplus Y$ は押し出しの完全列の右分裂を与える。よって、左分裂 $(p, q): W \oplus Y \to X$ が存在する。$pf + qu = \mathrm{id}_X$ だが、$f, u$ は section ではないから矛盾する。よって、下の完全列は分裂し、左分裂 $t: C \to W$ が取れる。$atgu = ataf = af$ だから、$tgu = f$

AR 列 $0 \to X \xrightarrow{u} Y \xrightarrow{v} Z \to 0$ は $Z$ に関して一意的

AR 列 $0 \to X' \xrightarrow{u'} Y' \xrightarrow{v'} Z \to 0$ が存在するとする。$u'$ は retraction ではないから

$$
\begin{array}{ccccccccc}
  0 &\to& X &\to& Y &\to& Z &\to& 0 \\
  && \uparrow{\scriptsize{f}} && \uparrow{\scriptsize{g}} && \parallel && \\
  0 &\to& X' &\to& Y' &\to& Z &\to& 0 \\
\end{array}
$$

が取れる。$f$ が同型を示せば良い。$f$ は同型でないと仮定する。$f$ は retraction ではないから、$h: Y' \to X$ が存在して、$f = hu'$。$s: Z \to Y$ を、$z \in Z$ に対して、$y' \in Y'$ を取り $g(y') - u(s(y'))$ と定義する。$s$ は元の AR 列の右分裂を与えてしまう

Source morphism $u: X \to Y$ に対して、$u$ は単射 $\Leftrightarrow$ $X$ は単射的ではない

$\Rightarrow$ は容易。$\Leftarrow$ を示す。$X$ は単射的ではないから、section ではない単射 $f: X \hookrightarrow E$ が存在する。よって、$g: Y \to E$ が存在して、$f = gu$。$f$ は単射だから、$u$ も単射

AR 列 $0 \to X \xrightarrow{u} Y \xrightarrow{v} Z \to 0$ に対して、$u$ は source morphism。逆に、単射な source morphism $X \xrightarrow{u} Y$ は AR 列に延長できる

[前半]
$g: Y \to Y$ が $gu = u$ を満たせば、$u$ は同型になることを示せば良い

$$
\begin{array}{ccccccccc}
  0 &\to& X &\to& Y &\to& Z &\to& 0 \\
  && \parallel && \downarrow{\scriptsize{g}} && \downarrow{\scriptsize{h}} && \\
  0 &\to& X &\to& Y &\to& Z &\to& 0
\end{array}
$$

と延長できる。$h$ が同型を示せば良い。$h$ が同型でないと仮定する。$h$ は retraction ではないから、$q: Z \to Y$ が存在して、$h = vq$。$r: Y \to X$ を、$y \in Y$ に対して $v(g(y) - q(v(y))) = v(g(y)) - h(v(y)) = 0$ だから $r(y) \coloneqq g(y) - q(v(y))$ で定義する。$r$ は左分裂を与えてしまう

[後半]
$u$ は単射だから、$0 \to X \xrightarrow{u} Y \xrightarrow{v} Z \to 0$ に延長できる。$Z$ が直既約なことを示せば良い。$Z = Z_1 \oplus Z_2$ とする。引き戻し $0 \to E_i \xrightarrow{\begin{pmatrix} b_i \\ -g_i \end{pmatrix}} Z_i \oplus Y \xrightarrow{(i_{Z_i}, v)} Z \to 0$ を取ると

$$
\begin{array}{ccccccccc}
  0 &\to& X &\to& Y &\to& Z &\to& 0 \\
  && \parallel && \uparrow{\scriptsize{g_i}} && \uparrow && \\
  0 &\to& X &\xrightarrow{a_i}& E_i &\xrightarrow{b_i}& Z_i &\to& 0
\end{array}
$$

ができる。$0 \to X \to E_i \to Z_i \to 0 \ (i = 1, 2)$ のいずれかは分裂しないことを示す。どちらも分裂すると仮定する。右分裂 $s_i: Z_i \to E_i$ が取れる。$s \coloneqq (g_1s_1, g_2s_2): Z = Z_1 \oplus Z_2 \to Y$ とすると、$s$ は $0 \to X \to Y \to Z \to 0$ の右分裂を与えてしまう。$0 \to X \to E_1 \to Z_1 \to 0$ は分裂しないとして良い。$a_1$ は retraction ではないから

$$
\begin{array}{ccccccccc}
  0 &\to& X &\to& Y &\to& Z &\to& 0 \\
  && \parallel && \uparrow{\scriptsize{g_1}} && \uparrow{\scriptsize{i_{Z_1}}} && \\
  0 &\to& X &\xrightarrow{a_1}& E_1 &\xrightarrow{b_1}& Z_1 &\to& 0 \\
  && \parallel && \uparrow{\scriptsize{g}} && \uparrow{\scriptsize{q}} && \\
  0 &\to& X &\to& Y &\to& Z &\to& 0
\end{array}
$$

ができる。$u$ は source morphism だから、$g_1g$ は同型。よって、$i_{Z_1}q$ も同型であり、$Z_2 = 0$

# $\mathrm{soc}(M)$

https://zenn.dev/ryoaq/books/mathematical-notes/viewer/math6#%E5%8D%8A%E5%8D%98%E7%B4%94%E7%92%B0

$R$: 環

$R$ 加群 $M$ に対して

$$
\mathrm{soc}(M) \coloneqq \sum_{S \subset M: \text{ 単純}} S
$$

$R$: 左 Artin 環

$$
\mathrm{soc}(M) = \{ x \in M \mid J(R)x = 0 \}
$$

$\subset$
任意の単純加群 $S \subset M$ に対して、$J(R)S = 0$ なことから従う

$\supset$
$R$ が左 Artin だから、$R / J(R)$ は半単純。$\{ x \in M \mid J(R)x = 0 \}$ は $R / J(R)$ 加群として半単純だから、$R$ 加群としても半単純

# ${}_AI$

$A$: 体 $k$ 上の有限次元代数
$e \in A$: 原始的冪等元

${}_AP \coloneqq Ae$
${}_AS \coloneqq \mathrm{top}({}_AP) = Ae / Je$

$P_A \coloneqq eA$
$S_A \coloneqq \mathrm{top}(P_A) = eA / eJ$

${}_AI \coloneqq D(P_A) = \mathrm{Hom}_k(P_A, k)$

$D(S_A) \subset {}_AI$ だが、以下が成り立つ

(1) $\mathrm{soc}({}_AI) = D(S_A)$
(2) $D(S_A) \simeq {}_AS$

(1)
$D$ は単純加群を保つから、$D(S_A) \subset \mathrm{soc}({}_AI)$。逆を示す。$M \subset {}_AI$ を単純部分加群とする。$D$ を適用すると、$D(M)$ は単純で、全射 $P_A \twoheadrightarrow D(M)$ がある。よって、$S_A \simeq D(M)$。再び $D$ を適用して、$D(S_A) \simeq M$

(2)
まず、$S_A \otimes_A {}_AS \simeq (eA / eJ) \otimes_A (Ae / Je) \simeq eAe / eJe \ne 0$。よって

$$
\mathrm{Hom}_A({}_AS, D(S_A)) \simeq D(S_A \otimes_A {}_AS) \simeq D(eAe / eJe) \ne 0
$$

から従う

# 中山同型 $\alpha_{P, P}(\varphi)$

$A$: 体 $k$ 上の有限次元代数
$e \in A$: 原始的冪等元

$P \coloneqq eA$
$\nu(P) = D(\mathrm{Hom}_A(P, A)) = D(Ae)$

$\mathrm{Hom}_A(P, P) = eAe$
$(eAe, eJ(A)e)$ は局所環

$0 \ne \varphi \in D(eAe / eJ(A)e) \subset D(eAe)$
$w \coloneqq \alpha_{P, P}(\varphi): P \to \nu(P) = D(Ae)$ は

$$
w(p)(q) = \varphi(pq) \quad (p \in P, q \in Ae)
$$

を満たす

$\mathrm{Ker}w = \mathrm{rad}(P)$

$\subset$ は $w \ne 0$ から従う。$\supset$ は $\mathrm{rad}(P) = eJ(A)$ から従う

$\mathrm{Im}w = \mathrm{soc}(\nu(P))$

$\mathrm{Im}w$ が単純なことから従う

# $Q \subset P \subset E$

$A$: Abel 圏

$A$ 内で

$$
Q \subset P \subset E
$$

とする

完全列 $0 \to P \to E \to P / E \to 0$, $0 \to Q \to E \to Q / E \to 0$ と射 $P \to E / Q$ から $D(A)$ の特三角たち

(A) $P \xrightarrow{i} E \to E / P \xrightarrow{\xi} P[1]$
(B) $Q \xrightarrow{j} E \to E / Q \xrightarrow{\eta} Q[1]$
(C) $P \to E / Q \to W \to P[1]$

ができる。(B) を回転すると

(B') $E \to E / Q \to Q[1] \xrightarrow{-j[1]} E[1]$

(A), (B'), (C) に八面体公理を適用すると、$D(A)$ の特三角

$$
E / P \to W \to Q[1] \xrightarrow{0} (E / P)[1]
$$

ができる。この特三角は分裂するから、$D(A)$ 内で $W \simeq (E / P) \oplus Q[1]$。八面体公理の可換図式は

$$
\begin{array}{ccccccc}
  P &\to& E &\to& E / P &\to& P[1] \\
  \parallel && \downarrow && \downarrow && \parallel \\
  P &\to& E / Q &\xrightarrow{\alpha}& (E / P) \oplus Q[1] &\xrightarrow{\beta}& P[1] \\
  \downarrow && \parallel && \downarrow && \downarrow{\scriptsize{i[1]}} \\
  E &\to& E / Q &\to& Q[1] &\xrightarrow{-j[1]}& E[1]
\end{array}
$$

$A \to D(A)$ の忠実性から、$p: E / Q \to E / P$, $k: Q \to P$ とすると、$\alpha = \begin{pmatrix} p \\ \eta \end{pmatrix}, \beta = (\xi, -k[1])$。よって

$$
P \to E / Q \xrightarrow{\begin{pmatrix}
  p \\
  \eta
\end{pmatrix}} (E / P) \oplus Q[1] \xrightarrow{(\xi, -k[1])} P[1]
$$

は特三角

# $P(a)$ に対応する AR 三角

$k$: 体
$Q$: サイクルを持たない有限な quiver

基本的に有限右 $kQ$ 加群を考える

$kQ$ の直既約な射影加群 (= PIM) は $P(a) \coloneqq a(kQ) \ (a \in Q_0)$。$Q$ の表現としては、各点 $x \in Q_0$ に対して、$P(a)_x$ を $a$ から $x$ へのパスたちが自由生成する $k$ 線形空間とし、arrow $x \xrightarrow{\alpha} y$ に対して、$k$ 線形写像 $P(a)_x \ni p \mapsto p\alpha \in P(a)_y$ を対応させたもの

$(kQ)^\mathrm{op} \simeq k(Q^\mathrm{op})$ だから、直既約かつ射影的な左 $kQ$ 加群 $\tilde{P}(a) \ (a \in Q_0)$ は、各点 $x \in Q_0$ に対して、$\tilde{P}(a)_x$ を $x$ から $a$ へのパスたちが自由生成する $k$ 線形空間とし、arrow $x \xrightarrow{\alpha} y$ に対して、$k$ 線形写像 $\tilde{P}(a)_y \ni p \mapsto \alpha p \in \tilde{P}(a)_x$ を対応させたもの

直既約な単射加群は $I(a) \coloneqq D(\tilde{P}(a)) \ (a \in Q_0)$。$D(\tilde{P}(a)_x) \simeq \tilde{P}(a)_x$ だから、$I(a)$ は、各点 $x \in Q_0$ に対して、$I(a)_x$ を $x$ から $a$ へのパスたちが自由生成する $k$ 線形空間とし、arrow $x \xrightarrow{\alpha} y$ に対して、$I(a)_x \to I(a)_y$ を

$$
p \mapsto \begin{cases}
  q &\quad (p = \alpha q \text{ と表せる}) \\
  0 &\quad (\text{その他})
\end{cases}
$$

で定めたものになる

$kQ$ 加群 $E(a) \ (a \in Q_0)$ を次のように定義する。各点 $x \in Q_0$ に対して、$E(a)_x$ を ($a$ から $x$ へのパス or $x$ から $a$ へのパス) が自由生成する $k$ 線形空間とし、arrow $x \xrightarrow{\alpha} y$ に対して、$E(a)_x \to E(a)_y$ を

$$
p \mapsto \begin{cases}
  p\alpha &\quad (p \text{ が } a \text{ から } x \text{ へのパス}) \\
  q &\quad (p \text{ が } x \text{ から } a \text{ へのパスかつ } p = \alpha q \text{ と表せる}) \\
  0 &\quad (\text{その他})
\end{cases}
$$

で定義する。$E(a)$ は、$a$ から $x$ へのパス上では $P(a)$ の定義を、長さ $0$ のパス $a$ 以外の $x$ から $a$ へのパス上では $I(a)$ の定義を採用した $Q$ の表現

$$
\begin{aligned}
  i_a&: P(a) \to E(a) \\
  p_a&: E(a)\to I(a)
\end{aligned}
$$

があり、完全列

$$
0 \to P(a) \to E(a) \to I(a) / \mathrm{soc}(I(a)) \to 0
$$

$$
0 \to \mathrm{rad}(P(a)) \to E(a) \to I(a) \to 0
$$

ができる。よって、$D^b(\mathrm{mod}\text{--}kQ)$ の特三角

$$
I(a)[-1] \to (I(a) / \mathrm{soc}(I(a)))[-1] \oplus \mathrm{rad}(P(a)) \to P(a) \xrightarrow{p_a \circ i_a} I(a)
$$

ができる。これが AR 三角なことを示す

$$
\mathrm{End}_{D^b(\mathrm{mod}\text{--}kQ)}(P(a)) \simeq \mathrm{End}_{kQ}(P(a)) = k
$$

$\varphi_0 \in D(\mathrm{End}_{kQ}(P(a))) \setminus \{0\}$ を $\varphi_0(\mathrm{id}_{P(a)}) = 1$ で定義する。中山同型 $\alpha_{P(a), P(a)}(\varphi_0): P(a) \to \nu(P(a)) \simeq D(\tilde{P}(a)) = I(a)$ が $p_a \circ i_a$ と整合的なことから従う

$D^b(\mathrm{mod}\text{--}kQ)$ 内の AR 三角

$$
I(a)[-1] \to C \to P(a) \xrightarrow{w} I(a)
$$

の $C \in D^b(\mathrm{mod}\text{--}kQ)$ を計算するだけなら、以下のようにもできる。$kQ$ は右遺伝的だから、$C \in D^b(\mathrm{mod}\text{--}kQ)$ 内で

$$
\begin{aligned}
  C &\simeq H^\cdot(C) \\
  &\simeq \mathrm{Ker}w \oplus (\mathrm{Coker}w)[-1] \\
  &\simeq \mathrm{rad}(P(a)) \oplus (I(a) / \mathrm{soc}(I(a)))[-1]
\end{aligned}
$$

# 具体例

$k$: 体

有限加群の圏で考える

$$
Q \coloneqq (1 \to 2 \to \cdots \to n)
$$

$kQ$ は $n \times n$ の上三角行列と同型

右 $kQ$ 加群は $k$ 線形空間 $V_1, \dots, V_n$ と $k$ 線型写像の列 $V_1 \xrightarrow{f_1} V_2 \xrightarrow{f_2} \cdots \xrightarrow{f_{n - 1}} V_n$ で与えられる

$1 \le i \le j \le n$ に対して、右 $kQ$ 加群 $M(i, j)$ を

$$
0 \to \cdots \to 0 \to \overset{i}{k} \xrightarrow{1} k \xrightarrow{1} \cdots \xrightarrow{1} \overset{j}{k} \to 0 \to \cdots \to 0
$$

で定義する。$\mathrm{End}_{kQ}(M(i, j)) = k$ だから、$M(i, j)$ は直既約。また、任意の右 $kQ$ 加群は $M(i, j)$ の有限直和と同型。これは端から削っていけばわかる

$M(i, j)$ が射影的 (つまり PIM) $\Leftrightarrow$ $j = n$
$M(i, j)$ が単射的 $\Leftrightarrow$ $i = 1$
$M(i, j)$ が単純 $\Leftrightarrow$ $i = j$

$$
\mathrm{Hom}_Q(M(i, j), M(i', j')) = \begin{cases}
  k &\quad (i' \le i \le j' \le j) \\
  0 &\quad (\text{その他})
\end{cases}
$$

つまり、「左端を伸ばす or 右端を削る」

左端を 1 つ伸ばす $\iota_{ij}: M(i, j) \hookrightarrow M(i - 1, j) \ (i > 1)$ と右端を 1 つ削る $\pi_{ij}: M(i, j) \twoheadrightarrow M(i, j - 1) \ (i < j)$ がある

$\iota_{ij}, \pi_{ij}$ は既約

$\pi_{ij}$ のみ示す。逆向きの射は $0$ のみだから、$\pi_{ij}$ は section でも retraction でもない。$f: M(i, j) \to M$ と $g: M \to M(i, j - 1)$ が存在して、$\pi_{ij} = g \circ f$ だとする。$M = \bigoplus_l M(i_l, j_l)$ と直既約分解する。ある $l$ が存在して、$f_l \ne 0$ かつ $g_l \ne 0$。$i_l = i$ かつ ($j_l = j - 1$ or $j_l = j$)。$j_l = j$ の場合は $f$ が section で、$j_l = j - 1$ の場合は $g$ が retraction

直既約加群間の既約射は $\pi_{ij}, \iota_{ij}$ の $k^\times$ 倍しかない

$\Gamma(\mathrm{mod}\text{--}kQ)$ を、頂点を直既約 $kQ$ 加群とし、$X$ から $Y$ に $\mathrm{dim}_k \mathrm{Irr}_{kQ}(X, Y)$ 本の arrow を生やした quiver とする。$\Gamma(\mathrm{mod}\text{--}kQ)$ は $\{ (i, j) \mid 1 \le i \le j \le n \}$ を頂点とし、$(i, j)$ からは $(i - 1, j)$ と $(i, j - 1)$ のうち頂点として有効なものたちに $1$ 本ずつ arrow がある。$n = 3$ の場合、$\Gamma(\mathrm{mod}\text{--}kQ)$ は以下のようになる

$$
\begin{array}{ccccccccc}
  &&&& M(1, 3) &&&& \\
  &&& \nearrow && \searrow &&& \\
  && M(2, 3) &&&& M(1, 2) && \\
  & \nearrow && \searrow && \nearrow && \searrow & \\
  M(3, 3) &&&& M(2, 2) &&&& M(1, 1)
\end{array}
$$

$j \ne n$ ならば、$M(i, j)$ で終わる AR 列が存在することを示す。まず、$i < j$ ならば、$M(i, j + 1) \oplus M(i + 1, j) \xrightarrow{(\pi_{i, j + 1}, \iota_{i + 1, j})} M(i, j)$ は sink morphism なことが定義からわかる

$$
0 \to M(i + 1, j + 1) \xrightarrow{\begin{pmatrix} \iota_{i + 1, j + 1} & -\pi_{i + 1, j + 1} \end{pmatrix}} M(i, j + 1) \oplus M(i + 1, j) \xrightarrow{(\pi_{i, j + 1}, \iota_{i + 1, j})} M(i, j) \to 0
$$

は AR 列。$i = j$ の場合も

$$
0 \to M(i + 1, j + 1) \xrightarrow{\iota_{i + 1, j + 1}} M(i, j + 1) \xrightarrow{\pi_{i, j + 1}} M(i, j) \to 0
$$

が AR 列になる。$kQ$ は右遺伝的だから、これらの AR 列は $D^b(\mathrm{mod}\text{--}kQ)$ の AR 三角を誘導する。$M(i, n)$ で終わる AR 三角は、$1 < i < n$ ならば

$$
M(1, i)[-1] \to M(i + 1, n) \oplus M(1, i - 1)[-1] \to M(i, n) \to M(1, i)
$$

であり、それ以外の場合は、成立しない項を $0$ にしたものになる。よって、$\Gamma(D^b(\mathrm{mod}\text{--}kQ))$ は

$$
\begin{array}{ccccccccccccccccc}
  M(2, 2)[-1] &&&& M(1, 1)[-1] &&&& M(1, 3) &&&& M(3, 3)[1] &&&& M(2, 2)[1] \\
  & \searrow && \nearrow && \searrow && \nearrow && \searrow && \nearrow && \searrow && \nearrow & \\
  && M(1, 2)[-1] &&&& M(2, 3) &&&& M(1, 2) &&&& M(2, 3)[1] && \\
  & \nearrow && \searrow && \nearrow && \searrow && \nearrow && \searrow && \nearrow && \searrow & \\
  M(1, 3)[-1] &&&& M(3, 3) &&&& M(2, 2) &&&& M(1, 1) &&&& M(1, 3)[1]
\end{array}
$$

Translation は同じ行の直前のものを対応させる写像になる

# t-構造

三角圏 $\mathcal{D}$ の t-構造とは、同型で閉じた充満部分圏 $\mathcal{D}^{\le 0}, \mathcal{D}^{\ge 0} \subset \mathcal{D}$ の組で、$\mathcal{D}^{\le n} \coloneqq \mathcal{D}^{\le 0}[-n], \mathcal{D}^{\ge n} \coloneqq \mathcal{D}^{\ge 0}[-n]$ とすると、以下の (1) 〜 (3) を満たすもののことをいう

(1) $X \in \mathcal{D}^{\le 0}$ と $Y \in \mathcal{D}^{\ge 1}$ に対して、$\mathrm{Hom}_{\mathcal{D}}(X, Y) = 0$
(2) $\mathcal{D}^{\le 0} \subset \mathcal{D}^{\le 1}$, $\mathcal{D}^{\ge 1} \subset \mathcal{D}^{\ge 0}$
(3) 任意の $Y \in \mathcal{D}$ に対して、$X \in \mathcal{D}^{\le 0}$, $Z \in \mathcal{D}^{\ge 1}$ と特三角 $X \to Y \to Z \to X[1]$ が存在する

$\mathcal{D}^{\le 0}, \mathcal{D}^{\ge 0} \subset \mathcal{D}$ が部分加法圏になることは少し下の補題から従う

$\mathcal{H} \coloneqq \mathcal{D}^{\le 0} \cap \mathcal{D}^{\ge 0}$

$A$: Abel 圏
$\mathcal{D}^{\le 0} \subset D^\star(A)$ を、正の次数のコホモロジーが消える複体のなす充満部分圏とする。$\mathcal{D}^{\ge 0} \subset D^\star(A)$ も同様に定義する。(2) は明らか。(3) は特三角

$$
\mathrm{smt}^{\le 0}(Y) \to Y \to \mathrm{smt}^{\ge 1}(Y) \to \mathrm{smt}^{\le 0}(Y)[1]
$$

があることから従う。(1) を示す。$\mathrm{smt}^{\ge 1}(Y)$ を考えれば、$Y^i = 0 \ (i < 1)$ として良い。擬同型 $X \leftarrow M$ と $K^\star(A)$ の射 $f: M \to Y$ があるとする。擬同型 $\mathrm{smt}^{\le 0}(M) \to M$ を考えれば、$M^i = 0 \ (i > 0)$ として良い。よって、$f = 0$

$\mathcal{H} \simeq A$

# Torsion pair

$A$: 加法圏
$T, F \subset A$: 充満部分圏
$(T, F)$ が $A$ 上の torsion pair とは

(i) 任意の $X \in T$, $Y \in F$ に対して、$\mathrm{Hom}_A(X, Y) = 0$
(ii) $X \in A$ が $\mathrm{Hom}_A(X, Y) = 0 \ (\forall Y \in F)$ を満たせば、$X \in T$
(iii) $Y \in A$ が $\mathrm{Hom}_A(X, Y) = 0 \ (\forall X \in T)$ を満たせば、$Y \in F$

を満たすことをいう

$T, F$ は同型で閉じた部分加法圏

[Lem]
$\mathcal{D}$: t-構造を持つ三角圏
$(\mathcal{D}^{\le 0}, \mathcal{D}^{\ge 1})$ は torsion pair

(i) 明らか

(ii) $X \in \mathcal{D}$ は $\mathrm{Hom}_{\mathcal{D}}(X, Y) = 0 \ (Y \in \mathcal{D}^{\ge 1})$ を満たすとする。特三角 $A \to X \to B \to A[1]$ で $A \in \mathcal{D}^{\le 0}, B \in \mathcal{D}^{\ge 1}$ を満たすものを取る。$\mathrm{Hom}_{\mathcal{D}}(-, B)$ を取れば、$0 = \mathrm{Hom}_{\mathcal{D}}(X, B) \to \mathrm{Hom}_{\mathcal{D}}(B, B) \to \mathrm{Hom}_{\mathcal{D}}(A[1], B) = 0$ は完全。$\mathrm{Hom}_{\mathcal{D}}(B, B) = 0$ だから $B = 0$。よって、$X \simeq A \in \mathcal{D}^{\le 0}$

(iii) $Y \in \mathcal{D}$ は $\mathrm{Hom}_{\mathcal{D}}(X, Y) = 0 \ (X \in \mathcal{D}^{\le 0})$ を満たすとする。特三角 $A \to Y \to B \to A[1]$ で $A \in \mathcal{D}^{\le 0}, B \in \mathcal{D}^{\ge 1}$ を満たすものを取る。$\mathrm{Hom}_{\mathcal{D}}(A, -)$ を取れば、$0 = \mathrm{Hom}_{\mathcal{D}}(A, Y) \to \mathrm{Hom}_{\mathcal{D}}(A, A) \to \mathrm{Hom}_{\mathcal{D}}(A, B[-1]) = 0$ は完全。$\mathrm{Hom}_{\mathcal{D}}(A, A) = 0$ だから $A = 0$。よって、$Y \simeq B \in \mathcal{D}^{\ge 1}$

# Repetitive algebra

$A$: 体 $k$ 上の有限次元代数

$Q \coloneqq D(A)$ は両側 $A$ 加群

単位的とは限らない $k$ 代数 $\hat{A}$ を、$k$ 線形空間としては $\hat{A} \coloneqq \bigoplus_{i \in \mathbb{Z}} A \oplus \bigoplus_{i \in \mathbb{Z}} Q$ とし、積を

$$
(a_i, \varphi_i) \cdot (b_i, \psi_i) \coloneqq (a_i b_i, a_{i + 1}\psi_i + \varphi_i b_i)
$$

で定義する。$(a_i, \varphi_i)$ を $\sum_i a_i E_{ii} + \sum_i \varphi_i E_{i + 1, i}$ と思うと見やすい

$\hat{A}$ 加群 $M$ には条件 $\hat{A}M = M$ を課す

$\hat{A}$ 加群と、$A$ 加群の族 $M_i \ (i \in \mathbb{Z})$ と $A$ 加群の射の族 $f'_i: Q \otimes_A M_i \to M_{i + 1}$ で $f'_{i + 1}(1 \otimes f'_i) = 0$ を満たすものは 1 対 1 対応する

$M$ を $\hat{A}$ 加群とする。$M_i \coloneqq E_{ii}M$ とし、$A \times M_i \ni (a, x_i) \mapsto (aE_{ii})x_i = E_{ii}(aE_{ii})x_i \in M_i$ で $A$ 加群とみなす。$f'_i(q \otimes x_i) \coloneqq (qE_{i + 1, i})x_i = E_{i + 1, i + 1}(qE_{i + 1, i})x_i \in M_{i + 1}$

逆に、$\cdots M_i \overset{f'_i}{\sim} M_{i + 1} \cdots$ とする。$M \coloneqq \bigoplus_i M_i$ とし、$\hat{A} \times M \ni (\sum_i a_i E_{ii} + \sum_i q_i E_{i + 1, i}, \sum_i x_i) \mapsto \sum_i a_i x_i + \sum_i f'_i(q_i \otimes x_i) \in M$ で $\hat{A}$ 加群とみなせば良い

$M, N$ を $\hat{A}$ 加群とする。$\hat{A}$ 加群の射 $h: M \to N$ は、$A$ 加群の射の族 $h_i: M_i \to N_i$ で

$$
\begin{array}{ccc}
  Q \otimes_A M_i &\xrightarrow{f'_i}& M_{i + 1} \\
  \downarrow{\scriptsize{1 \otimes h_i}} && \downarrow{\scriptsize{h_{i + 1}}} \\
  Q \otimes_A N_i &\xrightarrow{g'_i}& N_{i + 1}
\end{array}
$$

を満たすものと 1 対 1 対応する

$f'_i: Q \otimes_A M_i \to M_{i + 1}$ は $A$ 加群の射 $f_i: M_i \to \mathrm{Hom}_A(Q, M_{i + 1})$ を誘導し、$f_{i + 1, *} \circ f_i = 0$ を満たす

$h_i$ に対する条件は

$$
\begin{array}{ccc}
  M_i &\xrightarrow{f_i}& \mathrm{Hom}_A(Q, M_{i + 1}) \\
  \downarrow{\scriptsize{h_i}} && \downarrow{\scriptsize{h_{i + 1, *}}} \\
  N_i &\xrightarrow{g_i}& \mathrm{Hom}_A(Q, N_{i + 1})
\end{array}
$$

# $\hat{A}\text{--}\mathrm{mod}$ が Frobenius 圏になること

$\hat{A}\text{--}\mathrm{mod}$ は Frobenius 圏

[充分射影加群を持つこと]
$A$ 加群 $X$ に対して、$\hat{A}$ 加群 $L_n(X)$ を $L_n(X) \coloneqq (\cdots 0 \sim \overset{n}{X} \sim \overset{n + 1}{Q \otimes_A X} \sim 0 \cdots)$ で定義する。$\hat{A}$ 加群 $Y$ に対して

$$
\mathrm{Hom}_{\hat{A}}(L_n(X), Y) \simeq \mathrm{Hom}_A(X, Y_n)
$$

よって、$A$ 加群 $P$ が射影的ならば、$\hat{A}$ 加群 $L_n(P)$ も射影的。$M$ を有限 $\hat{A}$ 加群とする。射影的な有限 $A$ 加群 $P_n$ からの全射 $P_n \twoheadrightarrow M_n$ を取る。$M_n = 0$ ならば $P_n = 0$ とする。$\bigoplus_n L(P_n) \to M$ は射影的な有限 $\hat{A}$ 加群からの全射

[充分単射加群を持つこと]
$A$ 加群 $Y$ に対して、$\hat{A}$ 加群 $R_n(Y)$ を $R_n(Y) \coloneqq (\cdots 0 \sim \overset{n - 1}{\mathrm{Hom}_A(Q, Y)} \sim \overset{n}{Y} \sim 0 \cdots)$ で定義する。$\hat{A}$ 加群 $X$ に対して

$$
\mathrm{Hom}_{\hat{A}}(X, R_n(Y)) \simeq \mathrm{Hom}_A(X_n, Y)
$$

よって、$A$ 加群 $I$ が単射的ならば、$\hat{A}$ 加群 $R_n(I)$ も単射的。$M$ を有限 $\hat{A}$ 加群とする。単射的な有限 $A$ 加群 $I_n$ への単射 $M_n \hookrightarrow I_n$ を取る。$M_n = 0$ ならば $I_n = 0$ とする。$M \to \bigoplus_n R(I_n)$ は単射的な有限 $\hat{A}$ 加群への単射

[射影加群 $\Rightarrow$ 単射加群]
射影的な有限 $A$ 加群 $P$ に対して、$\mathrm{Hom}_A(Q, Q \otimes_A P) \simeq \nu^{-1}(\nu(P)) \simeq P$。よって

$$
L_n(P) \simeq R_{n + 1}(Q \otimes_A P) \simeq R_{n + 1}(\nu(P))
$$

[単射加群 $\Rightarrow$ 射影加群]
単射的な有限 $A$ 加群 $I$ に対して、$Q \otimes_A \mathrm{Hom}_A(Q, I) \simeq \nu(\nu^{-1}(I)) \simeq I$。よって

$$
R_n(I) \simeq L_{n - 1}(\mathrm{Hom}(Q, I)) = L_{n - 1}(\nu^{-1}(I))
$$

$A\text{--}\underline{\mathrm{mod}}$ は三角圏

加法的関手 $F: A\text{--}\mathrm{mod} \to \hat{A}\text{--}\mathrm{mod} \to \hat{A}\text{--}\underline{\mathrm{mod}}$ は忠実充満

充満なことは明らか。忠実なことを示す。$M, N \in A\text{--}\mathrm{mod}$ とする。$f: M \to N$ を $A$ 加群の射とする。$\underline{f} = 0$ ならば $f = 0$ を示せば良い。単射的な有限 $\hat{A}$ 加群 $J$ が存在して、$f$ は $M \to J \to N$ と分解する。単射的な有限 $A$ 加群 $I$ と単射 $M \hookrightarrow I$ を取る。$\hat{A}$ 加群の単射 $M \hookrightarrow R_0(I) = (\cdots 0 \sim \overset{-1}{\mathrm{Hom}_A(Q, I)} \to \overset{0}{I} \sim 0 \cdots)$ がある

$$
\begin{array}{ccc}
  M &\hookrightarrow& R_0(I) \\
  & \searrow & \downarrow \\
  && J
\end{array}
$$

と分解するから、$f$ は $M \hookrightarrow R_0(I) \xrightarrow{g} N$ と分解するとして良い。$g_0: I \to N$ は $\nu^{-1}(g_0): \nu^{-1}(I) \to \nu^{-1}(N)$ が消える。よって、$g_0 = 0$ だから $f = g_0 \circ (M \hookrightarrow I) = 0$

[Lem]
$M, N \in A\text{--}\mathrm{mod}$

$$
\underline{\mathrm{Hom}}_{\hat{A}}(M, N[i]) \simeq \mathrm{Ext}_A^i(M, N)
$$

$\hat{A}$ 加群 $N$ の単射分解 $0 \to N \to I^0 \to I^1 \to \cdots$ と射影分解 $\cdots \to P^{-2} \to P^{-1} \to N \to 0$ を取る。$E \coloneqq (\cdots \to P^{-2} \to P^{-1} \to I^0 \to I^1 \to \cdots) \in K(\hat{A}\text{--}\mathrm{mod})$ は acyclic。$Z^i \coloneqq \mathrm{Ker} d^i_E = \mathrm{Im} d^{i - 1}_E$ とすると、$N[i] \simeq Z^i$。$\mathrm{Hom}_{\hat{A}}(M, Z^i) \simeq \mathrm{Hom}_{C(\hat{A}\text{--}\mathrm{mod})}(M, E[i])$ だが

$$
\underline{\mathrm{Hom}}_{\hat{A}}(M, Z^i) \simeq \mathrm{Hom}_{K(\hat{A}\text{--}\mathrm{mod})}(M, E[i])
$$

もわかる。よって

$$
\begin{aligned}
  \underline{\mathrm{Hom}}_{\hat{A}}(M, N[i]) &\simeq \underline{\mathrm{Hom}}_{\hat{A}}(M, Z^i) \\
  &\simeq \mathrm{Hom}_{K(\hat{A}\text{--}\mathrm{mod})}(M, E[i]) \\
  &\simeq H^i(\mathrm{Hom}^\cdot_{\hat{A}}(M, E))
\end{aligned}
$$

$N$ の射影分解を特別なものに取り替える。射影的 $A$ 加群 $P_{n, i} \ (n < 0, i \ge 0)$ で $P^n = \bigoplus_{i \ge 0} L_i(P_{n, i}) \ (n < 0)$ と表せるとして良い

$$
\begin{aligned}
  \mathrm{Hom}_{\hat{A}}(M, P^n) &= \bigoplus_{i \ge 0} \mathrm{Hom}_{\hat{A}}(M, L_i(P_{n, i})) \\
  &= \bigoplus_{i \ge 0} \mathrm{Hom}_{\hat{A}}(M, R_{i + 1}(\nu(P_{n, i}))) \\
  &= \bigoplus_{i \ge 0} \mathrm{Hom}_A(M_{i + 1}, \nu(P_{n, i})) \\
  &= 0
\end{aligned}
$$

だから

$$
\begin{aligned}
  \underline{\mathrm{Hom}}_{\hat{A}}(M, N[i]) &\simeq H^i(\mathrm{Hom}^\cdot_{\hat{A}}(M, E)) \\
  &\simeq H^i(\mathrm{Hom}^\cdot_{\hat{A}}(M, I)) \\
  &(\simeq \mathrm{Ext}_{\hat{A}}^i(M, N))
\end{aligned}
$$

ただし、$I \coloneqq (0 \to I^0 \to I^1 \to \cdots)$。さらに、$N$ の単射分解を特別なものに取り替える。単射的 $A$ 加群 $I_{n, i} \ (n \ge 0, i \le 0)$ で $I^n = \bigoplus_{i \le 0} R_i(I_{n, i}) \ (n \ge 0)$ と表せるとして良い

$$
\begin{aligned}
  \mathrm{Hom}_{\hat{A}}(M, I^n) &= \bigoplus_{i \le 0} \mathrm{Hom}_{\hat{A}}(M, R_i(I_{n, i})) \\
  &= \bigoplus_{i \le 0} \mathrm{Hom}_A(M_i, I_{n, i}) \\
  &= \mathrm{Hom}_A(M, I_{n, 0})
\end{aligned}
$$

$0 \to M \to I_{0, 0} \to I_{1, 0} \to \cdots$ は $A$ 加群 $N$ の単射分解だから

$$
\begin{aligned}
  \underline{\mathrm{Hom}}_{\hat{A}}(M, N[i]) &\simeq H^i(\mathrm{Hom}^\cdot_{\hat{A}}(M, I)) \\
  &\simeq H^i(\mathrm{Hom}^\cdot_A(M, I_{\cdot, 0})) \\
  &\simeq \mathrm{Ext}_A^i(M, N) \\
\end{aligned}
$$

# $T(A)$ との関係

$A$: 体 $k$ 上の有限次元代数

$T(A)$ は $k$ 線形空間 $T(A) \coloneqq A \oplus Q$ に

$$
(a, \varphi) \cdot (b, \psi) \coloneqq (ab, a\psi + \varphi b)
$$

で積を入れた単位的 $k$ 代数。$T(A)$ は $0$ 次を $A$ とし、$1$ 次を $Q$ とすると、$\mathbb{Z}$ 次数付き $k$ 代数になる。$\mathbb{Z}$ 次数付き有限 $T(A)$ 加群の圏を $T(A)\text{--}\mathrm{mod}^\mathbb{Z}$ で表す

$\hat{A}\text{--}\mathrm{mod} \simeq T(A)\text{--}\mathrm{mod}^\mathbb{Z}$

# one-point extension, one-point coextension

$k$: 体
$A$: 有限次元 $k$ 代数
$S$: 有限次元単純 $k$ 代数
$M$: 有限次元 $A$-$S$ 両側加群

$$
A[M] \coloneqq \left\{ \begin{pmatrix}
  a & m \\
  0 & s
\end{pmatrix} \middle| a \in A, m \in M, s \in S \right\}
$$

は $k$ 代数になる

$A_n$ を $k$ 上の $n \times n$ 上三角行列たちとすると、$k^n$ は $A_n$-$k$ 両側加群であり、$A_n[k^n] \simeq A_{n + 1}$

[Lem]
有限次元 $k$ 代数 $B$ に対して、$B$ が $A[M]$ と表せることと、$B$ が単純な単射加群を持つことは同値

[$\Rightarrow$]
$k$ 上の斜体 $D$ が存在して、$S \simeq M_n(D)$。横ベクトル $P \coloneqq D^n$ を右 $A[M]$ 加群とみなす。$P$ は単純かつ射影的な右 $A[M]$ 加群。よって、$D(P)$ は単純かつ射影的な左 $A[M]$ 加群

[$\Leftarrow$]
$P \coloneqq D(I)$ は単純かつ射影的な右 $B$ 加群。$B_B$ の PIM への分解を固定し、$P$ と同型な PIM の直和を $Q \subset B_B$ とする。$Q$ に対応する冪等元を $e \in B$ とし、$f \coloneqq 1 - e \in B$ とする。$eBf = 0$ を示す。$0 \ne x \in eBf$ とすると、$t: fB \xrightarrow{x \cdot} eB = Q$ は $0$ でない。よって、$\pi: Q \to P$ が存在して、$\pi \circ t: fB \to P$ は $0$ でない。$P$ は単純だから、$\pi \circ t$ は全射。$P$ は射影的だから、$P$ が $fB$ の直和因子になって矛盾する

$$
S \coloneqq eBe = \mathrm{End}_B(Q) \simeq M_r(\mathrm{End}_B(P))
$$

は単純 $k$ 代数。よって、$A \coloneqq fBf$, $M \coloneqq fBe$ とすれば良い

$D(M)$ は $S$-$A$ 両側加群だが

$$
[M]A \coloneqq \left\{ \begin{pmatrix}
  s & \varphi \\
  0 & a
\end{pmatrix} \middle| s \in S, \varphi \in D(M), a \in A \right\}
$$

も $k$ 代数になる

$$
([M]A)^\mathrm{op} \simeq A^\mathrm{op}[D(M)]
$$

[Lem]
有限次元 $k$ 代数 $B$ に対して、$B$ が $[M]A$ と表せることと、$B$ が単純な射影加群を持つことは同値

# 安定圏での同型

$(B, S)$: Frobenius 圏

$\underline{E}$ 内で $X \simeq Y$ $\Leftrightarrow$ ある $S$-単射的対象 $I, J$ が存在して、$E$ 内で $X \oplus I \simeq Y \oplus J$

TODO

# $\hat{A}\text{--}\mathrm{mod}$ の t-構造

$A$: 体 $k$ 上の有限次元代数

$\hat{A}\text{--}\mathrm{mod}$ は t-構造を持ち、heart は $A\text{--}\mathrm{mod}$ と圏同値

TODO
