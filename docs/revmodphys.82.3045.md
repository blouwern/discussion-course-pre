REVIEWS OF MODERN PHYSICS, VOLUME 82, OCTOBER–DECEMBER 2010

Colloquium: Topological insulators
M. Z. Hasan*
Joseph Henry Laboratories, Department of Physics, Princeton University, Princeton, New
Jersey 08544, USA

C. L. Kane†
Department of Physics and Astronomy, University of Pennsylvania, Philadelphia,
Pennsylvania 19104, USA

共Published 8 November 2010兲
Topological insulators are electronic materials that have a bulk band gap like an ordinary insulator but
have protected conducting states on their edge or surface. These states are possible due to the
combination of spin-orbit interactions and time-reversal symmetry. The two-dimensional 共2D兲
topological insulator is a quantum spin Hall insulator, which is a close cousin of the integer quantum
Hall state. A three-dimensional 共3D兲 topological insulator supports novel spin-polarized 2D Dirac
fermions on its surface. In this Colloquium the theoretical foundation for topological insulators and
superconductors is reviewed and recent experiments are described in which the signatures of
topological insulators have been observed. Transport experiments on HgTe/ CdTe quantum wells are
described that demonstrate the existence of the edge states predicted for the quantum spin Hall
insulator. Experiments on Bi1−xSbx, Bi2Se3, Bi2Te3, and Sb2Te3 are then discussed that establish these
materials as 3D topological insulators and directly probe the topology of their surface states. Exotic
states are described that can occur at the surface of a 3D topological insulator due to an induced
energy gap. A magnetic gap leads to a novel quantum Hall state that gives rise to a topological
magnetoelectric effect. A superconducting energy gap leads to a state that supports Majorana
fermions and may provide a new venue for realizing proposals for topological quantum computation.
Prospects for observing these exotic states are also discussed, as well as other potential device
applications of topological insulators.
DOI: 10.1103/RevModPhys.82.3045

PACS number共s兲: 73.20.⫺r, 73.43.⫺f, 85.75.⫺d, 74.90.⫹n

CONTENTS
I. Introduction
II. Topological Band Theory
A. The insulating state
B. The quantum Hall state
1. The TKNN invariant
2. Graphene, Dirac electrons, and Haldane
model
3. Edge states and the bulk-boundary
correspondence
C. Z2 topological insulator
D. Topological superconductor, Majorana fermions
1. Bogoliubov–de Gennes theory
2. Majorana fermion boundary states
3. Periodic Table
III. Quantum Spin Hall Insulator
A. Model system: Graphene
B. HgTe/ CdTe quantum well structures
IV. 3D Topological Insulators
A. Strong and weak topological insulators
B. The first 3D topological insulator: Bi1−xSbx
C. Second generation materials: Bi2Se3, Bi2Te3, and
Sb2Te3

V. Exotic Broken Symmetry Surface Phases
A. Quantum Hall effect and topological
magnetoelectric effect
1. Surface quantum Hall effect
2. Topological magnetoelectric effect and
axion electrodynamics
B. Superconducting proximity effect
1. Majorana fermions and topological
quantum computing
2. Majorana fermions on topological insulators
VI. Conclusion and Outlook
Acknowledgments
References

3045
3046
3046
3047
3047
3047
3048
3049
3050
3050
3051
3051
3052
3052
3053
3054
3054
3055

3061
3061
3061
3062
3062
3063
3064
3064
3065

I. INTRODUCTION

A recurring theme in condensed-matter physics has
been the discovery and classification of distinctive
phases of matter. Often, phases can be understood using
Landau’s approach, which characterizes states in terms
of underlying symmetries that are spontaneously broken. Over the past 30 years, the study of the quantum
Hall effect has led to a different classification paradigm
based on the notion of topological order 共Thouless et al.,
1982; Wen, 1995兲. The state responsible for the quantum
Hall effect does not break any symmetries, but it defines
a topological phase in the sense that certain fundamental properties 共such as the quantized value of the Hall

3058

*mzhasan@princeton.edu
†

kane@physics.upenn.edu

0034-6861//82共4兲/3045共23兲

3061

3045

© 2010 The American Physical Society

3046

M. Z. Hasan and C. L. Kane: Colloquium: Topological insulators

conductance and the number of gapless boundary
modes兲 are insensitive to smooth changes in material
parameters and cannot change unless the system passes
through a quantum phase transition.
In the past five years a new field has emerged in
condensed-matter physics based on the realization that
the spin-orbit interaction can lead to topological insulating electronic phases 共Kane and Mele, 2005a, 2005b; Fu,
Kane, and Mele, 2007; Moore and Balents, 2007; Roy,
2009b兲 and on the prediction and observation of these
phases in real materials 共Bernevig, Hughes, and Zhang,
2006; Fu and Kane, 2007; König et al., 2007; Hsieh et al.,
2008; Xia, Qian, Hsieh, Wray, et al., 2009; Zhang, Liu, et
al., 2009兲. A topological insulator, like an ordinary insulator, has a bulk energy gap separating the highest occupied electronic band from the lowest empty band. The
surface 共or edge in two dimensions兲 of a topological insulator, however, necessarily has gapless states that are
protected by time-reversal symmetry. The topological insulator is closely related to the two-dimensional 共2D兲
integer quantum Hall state, which also has unique edge
states. The surface 共or edge兲 states of a topological insulator lead to a conducting state with properties unlike
any other known one-dimensional 共1D兲 or 2D electronic
systems. In addition to their fundamental interest, these
states are predicted to have special properties that could
be useful for applications ranging from spintronics to
quantum computation.
The concept of topological order 共Wen, 1995兲 is often
used to characterize the intricately correlated fractional
quantum Hall states 共Tsui, Stormer, and Gossard, 1982兲,
which require an inherently many-body approach to understand 共Laughlin, 1983兲. However, topological considerations also apply to the simpler integer quantum Hall
states 共Thouless et al., 1982兲, for which an adequate description can be formulated in terms of single-particle
quantum mechanics. In this regard, topological insulators are similar to the integer quantum Hall effect. Due
to the presence of a single-particle energy gap, electronelectron interactions do not modify the state in an essential way. Topological insulators can be understood within
the framework of the band theory of solids 共Bloch,
1929兲. It is remarkable that after more than 80 years,
there are still treasures to be uncovered within band
theory.
In this Colloquium, we review the theoretical and experimental foundations of this rapidly developing field.
We begin in Sec. II with an introduction to topological
band theory, in which we explain the topological order
in the quantum Hall effect and in topological insulators.
We also give a short introduction to topological superconductors, which can be understood within a similar
framework. A unifying feature of these states is the
bulk-boundary correspondence, which relates the topological structure of bulk crystal to the presence of gapless boundary modes. Section III describes the 2D topological insulator, also known as a quantum spin Hall
insulator, and discusses the discovery of this phase in
HgCdTe quantum wells. Section IV is devoted to threedimensional 共3D兲 topological insulators. We review their
Rev. Mod. Phys., Vol. 82, No. 4, October–December 2010

experimental discovery in Bi1−xSbx, as well as more recent work on “second-generation” materials Bi2Se3 and
Bi2Te3. Section V focuses on exotic states that can occur
at the surface of a topological insulator due to an induced energy gap. An energy gap induced by a magnetic
field or proximity to a magnetic material leads to a novel
quantum Hall state along with a topological magnetoelectric effect. An energy gap due to proximity with a
superconductor leads to a state that supports Majorana
fermions and may provide a new venue for realizing proposals for topological quantum computation. In Sec. VI
we conclude with a discussion of new materials, new experiments, and open problems.
Some aspects of this subject have been described in
other reviews, including the review of the quantum spin
Hall effect by König et al. 共2008兲 and surveys by Moore
共2010兲 and Qi and Zhang 共2010兲.

II. TOPOLOGICAL BAND THEORY
A. The insulating state

The insulating state is the most basic state of matter.
The simplest insulator is an atomic insulator, with electrons bound to atoms in closed shells. Such a material is
electrically inert because it takes a finite energy to dislodge an electron. Stronger interaction between atoms
in a crystal leads to covalent bonding. One of the triumphs of quantum mechanics in the 20th century was
the development of the band theory of solids, which provides a language for describing the electronic structure
of such states. This theory exploits the translational symmetry of the crystal to classify electronic states in terms
of their crystal momentum k, defined in a periodic Brillouin zone. The Bloch states 兩um共k兲典, defined in a single
unit cell of the crystal, are eigenstates of the Bloch
Hamiltonian H共k兲. The eigenvalues Em共k兲 define energy
bands that collectively form the band structure. In an
insulator an energy gap separates the occupied valenceband states from the empty conduction-band states.
Though the gap in an atomic insulator, such as solid argon, is much larger than that of a semiconductor, there is
a sense in which both belong to the same phase. One can
imagine tuning the Hamiltonian so as to interpolate continuously between the two without closing the energy
gap. Such a process defines a topological equivalence
between different insulating states. If one adopts a
slightly coarser “stable” topological classification
scheme, which equates states with different numbers of
trivial core bands, then all conventional insulators are
equivalent. Indeed, such insulators are equivalent to the
vacuum, which according to Dirac’s relativistic quantum
theory also has an energy gap 共for pair production兲, a
conduction band 共electrons兲, and a valence band 共positrons兲.
Are all electronic states with an energy gap topologically equivalent to the vacuum? The answer is no, and
the counterexamples are fascinating states of matter.

3047

M. Z. Hasan and C. L. Kane: Colloquium: Topological insulators

B. The quantum Hall state

(a) Insulating State

(b)

(c)

E

The simplest counterexample is the integer quantum
Hall state 共von Klitzing, Dorda, and Pepper, 1980;
Prange and Girvin, 1987兲, which occurs when electrons
confined to two dimensions are placed in a strong magnetic field. The quantization of the electrons’ circular
orbits with cyclotron frequency ␻c leads to quantized
Landau levels with energy ⑀m = ប␻c共m + 1 / 2兲. If N Landau levels are filled and the rest are empty, then an energy gap separates the occupied and empty states just as
in an insulator. Unlike an insulator, though, an electric
field causes the cyclotron orbits to drift, leading to a Hall
current characterized by the quantized Hall conductivity,

␴xy = Ne2/h.

共1兲

The quantization of ␴xy has been measured to 1 part in
109 共von Klitzing, 2005兲. This precision is a manifestation
of the topological nature of ␴xy.
Landau levels can be viewed as a “band structure.”
Since the generators of translations do not commute
with one another in a magnetic field, electronic states
cannot be labeled with momentum. However, if a unit
cell with area 2␲បc / eB enclosing a flux quantum is defined, then lattice translations do commute, so Bloch’s
theorem allows states to be labeled by 2D crystal momentum k. In the absence of a periodic potential, the
energy levels are simply the k independent Landau levels Em共k兲 = ⑀m. In the presence of a periodic potential
with the same lattice periodicity, the energy levels will
disperse with k. This leads to a band structure that looks
identical to that of an ordinary insulator.

1. The TKNN invariant

What is the difference between a quantum Hall state
characterized by Eq. 共1兲 and an ordinary insulator? The
answer, explained by Thouless, Kohmoto, Nightingale,
and den Nijs 共1982兲 共TKNN兲, is a matter of topology. A
2D band structure consists of a mapping from the crystal
momentum k 共defined on a torus兲 to the Bloch Hamiltonian H共k兲. Gapped band structures can be classified
topologically by considering the equivalence classes of
H共k兲 that can be continuously deformed into one another without closing the energy gap. These classes are
distinguished by a topological invariant n 僆 Z 共Z denotes
the integers兲 called the Chern invariant.
The Chern invariant is rooted in the mathematical
theory of fiber bundles 共Nakahara, 1990兲, but it can be
understood physically in terms of the Berry phase
共Berry, 1984兲 associated with the Bloch wave functions
兩um共k兲典. Provided there are no accidental degeneracies
when k is transported around a closed loop, 兩um共k兲典 acquires a well defined Berry phase given by the line integral of Am = i具um兩ⵜk兩um典. This may be expressed as a surface integral of the Berry flux Fm = ⵜ ⫻ Am. The Chern
invariant is the total Berry flux in the Brillouin zone,
Rev. Mod. Phys., Vol. 82, No. 4, October–December 2010

EG

−π /a

0 k −π /a

(d) Quantum Hall State (e)

(f)

E

B

hωc

−π /a

0 k −π /a

FIG. 1. 共Color online兲 States of matter. 共a兲–共c兲 The insulating
state. 共a兲 An atomic insulator. 共b兲 A simple model insulating
band structure. 共d兲–共f兲 The quantum Hall state. 共d兲 The cyclotron motion of electrons. 共e兲 The Landau levels, which may be
viewed as a band structure. 共c兲 and 共f兲 Two surfaces which
differ in their genus, g. 共c兲 g = 0 for the sphere and 共f兲 g = 1 for
the donut. The Chern number n that distinguishes the two
states is a topological invariant similar to the genus.

nm =

1
2␲

冕

d 2k F m .

共2兲

nm is integer quantized for reasons analogous to the
quantization of the Dirac magnetic monopole. The total
Chern number, summed over all occupied bands, n
N
= 兺m=1
nm is invariant even if there are degeneracies between occupied bands, provided the gap separating occupied and empty bands remains finite. TKNN showed
that ␴xy, computed using the Kubo formula, has the
same form, so that N in Eq. 共1兲 is identical to n. The
Chern number n is a topological invariant in the sense
that it cannot change when the Hamiltonian varies
smoothly. This helps to explain the robust quantization
of ␴xy.
The meaning of Eq. 共2兲 can be clarified by a simple
analogy. Rather than maps from the Brillouin zone to a
Hilbert space, consider simpler maps from two to three
dimensions, which describe surfaces. 2D surfaces can be
topologically classified by their genus g, which counts
the number of holes. For instance, a sphere 关Fig. 1共c兲兴
has g = 0, while a donut 关Fig. 1共f兲兴 has g = 1. A theorem in
mathematics due to Gauss and Bonnet 共Nakahara, 1990兲
states that the integral of the Gaussian curvature over a
closed surface is a quantized topological invariant, and
its value is related to g. The Chern number is an integral
of a related curvature.
2. Graphene, Dirac electrons, and Haldane model

A simple example of the quantum Hall effect in a
band theory is provided by a model of graphene in a
periodic magnetic field introduced by Haldane 共1988兲.
We briefly digress here to introduce graphene because it
will provide insight into the conception of the 2D quantum spin Hall insulator and because the physics of Dirac
electrons present in graphene has important parallels at
the surface of a 3D topological insulator.

3048

M. Z. Hasan and C. L. Kane: Colloquium: Topological insulators

Graphene is a 2D form of carbon that is of current
interest 共Novoselov et al., 2005; Zhang et al., 2005; Geim
and Novoselov, 2007; Castro Neto et al., 2009兲. What
makes graphene interesting electronically is the fact that
the conduction band and valence band touch each other
at two distinct points in the Brillouin zone. Near those
points the electronic dispersion resembles the linear dispersion of massless relativistic particles, described by the
Dirac equation 共DiVincenzo and Mele, 1984; Semenoff,
1984兲. The simplest description of graphene employs a
two band model for the pz orbitals on the two equivalent
atoms in the unit cell of graphene’s honeycomb lattice.
The Bloch Hamiltonian is then a 2 ⫻ 2 matrix,
H共k兲 = h共k兲 · ␴
ជ,

共3兲

where ␴
ជ = 共␴x , ␴y , ␴z兲 are Pauli matrices and h共k兲
= „hx共k兲 , hy共k兲 , 0…. The combination of inversion 共P兲 and
time-reversal 共T兲 symmetry requires hz共k兲 = 0 because P
takes hz共k兲 to −hz共−k兲, while T takes hz共k兲 to +hz共−k兲.
The Dirac points occur because the two components
h共k兲 can have point zeros in two dimensions. In
graphene they occur at two points, K and K⬘ = −K,
whose locations at the Brillouin-zone corners are fixed
by graphene’s rotational symmetry. For small q ⬅ k − K,
h共q兲 = បvFq, where vF is a velocity, so H共q兲 = បvFq · ␴
ជ has
the form of a 2D massless Dirac Hamiltonian.
The degeneracy at the Dirac point is protected by P
and T symmetry. By breaking these symmetries the degeneracy can be lifted. For instance, P symmetry is violated if the two atoms in the unit cell are inequivalent.
This allows hz共k兲 to be nonzero. If hz共k兲 is small, then
near K 关Eq. 共3兲兴 becomes a massive Dirac Hamiltonian,
H共q兲 = បvFq · ␴
ជ + m␴z ,

共4兲

where m = hz共K兲. The dispersion E共q兲 = ± 冑兩បvFq兩2 + m2

has an energy gap 2兩m兩. Note that T symmetry requires
the Dirac point at K⬘ to have a mass m⬘ = hz共K⬘兲 with the
same magnitude and sign, m⬘ = m. This state describes an
ordinary insulator.
Haldane 共1988兲 imagined lifting the degeneracy by
breaking T symmetry with a magnetic field that is zero
on the average but has the full symmetry on the lattice.
This perturbation allows nonzero hz共k兲 and introduces a
mass to the Dirac points. However, P symmetry requires
the masses at K and K⬘ to have opposite signs, m⬘ = −m.
Haldane showed that this gapped state is not an insulator but rather a quantum Hall state with ␴xy = e2 / h.
This nonzero Hall conductivity can be understood in
terms of Eq. 共2兲. For a two level Hamiltonian of the
form of Eq. 共3兲 it is well known that the Berry flux
共Berry, 1984兲 is related to the solid angle subtended by
the unit vector ĥ共k兲 = h共k兲 / 兩h共k兲兩, so that Eq. 共2兲 takes
the form
n=

1
4␲

冕

d2k共⳵kxĥ ⫻ ⳵kyĥ兲 · ĥ.

共5兲

This simply counts the number of times ĥ共k兲 wraps
around the unit sphere as a function of k. When the
Rev. Mod. Phys., Vol. 82, No. 4, October–December 2010

Conduction Band

E
Insulator

n=0

(a)

(b)
EF

Quantum Hall
n=1
State
Valence Band
−π /a

0

k −π /a

FIG. 2. 共Color online兲 The interface between a quantum Hall
state and an insulator has chiral edge mode. 共a兲 The skipping
cyclotron orbits. 共b兲 The electronic structure of a semi-infinite
strip described by the Haldane model. A single edge state connects the valence band to the conduction band.

masses m = m⬘ = 0, ĥ共k兲 is confined to the equator hz = 0,
with a unit 共and opposite兲 winding around each of the
Dirac points where 兩h兩 = 0. For small but finite m, 兩h兩
⫽ 0 everywhere, and ĥ共K兲 visits the north or south pole,
depending on the sign of m. It follows that each Dirac
point contributes ±e2 / 2h to ␴xy. In the insulating state
with m = m⬘ the two cancel, so ␴xy = 0. In the quantum
Hall state they add.
It is essential that there were an even number of Dirac
points since otherwise the Hall conductivity would be
quantized to a half integer. This is in fact guaranteed by
the fermion doubling theorem 共Nielssen and Ninomiya,
1983兲, which states that for a T invariant system Dirac
points must come in pairs. We return to this issue in Sec.
IV, where the surface of a topological insulator provides
a loophole for this theorem.
3. Edge states and the bulk-boundary correspondence

A fundamental consequence of the topological classification of gapped band structures is the existence of
gapless conducting states at interfaces where the topological invariant changes. Such edge states are well
known at the interface between the integer quantum
Hall state and vacuum 共Halperin, 1982兲. They may be
understood in terms of the skipping motion electrons
execute as their cyclotron orbits bounce off the edge
关Fig. 2共a兲兴. Importantly, the electronic states responsible
for this motion are chiral in the sense that they propagate in one direction only along the edge. These states
are insensitive to disorder because there are no states
available for backscattering—a fact that underlies the
perfectly quantized electronic transport in the quantum
Hall effect.
The existence of such “one way” edge states is deeply
related to the topology of the bulk quantum Hall state.
Imagine an interface where a crystal slowly interpolates
as a function of distance y between a quantum Hall state
共n = 1兲 and a trivial insulator 共n = 0兲. Somewhere along
the way the energy gap has to vanish because otherwise
it is impossible for the topological invariant to change.
There will therefore be low energy electronic states
bound to the region where the energy gap passes
through zero. This interplay between topology and gap-

3049

M. Z. Hasan and C. L. Kane: Colloquium: Topological insulators

less modes is ubiquitous in physics and has appeared in
many contexts. It was originally found by Jackiw and
Rebbi 共1976兲 in their analysis of a 1D field theory. Similar ideas were used by Su, Schrieffer, and Heeger 共1979兲
to describe soliton states in polyacetalene.
A simple theory of the chiral edge states based on
Jackiw and Rebbi 共1976兲 can be developed using the two
band Dirac model 共4兲. Consider an interface where the
mass m at one of the Dirac points changes sign as a
function of y. We thus let m → m共y兲, where m共y兲 ⬎ 0
gives the insulator for y ⬎ 0 and m共y兲 ⬍ 0 gives the quantum Hall state for y ⬍ 0. Assume m⬘ ⬎ 0 is fixed. The
ជ in
Schrödinger equation, obtained by replacing q by −iⵜ
Eq. 共4兲, has a simple and elegant exact solution,

冉冕

␺qx共x,y兲 ⬀ eiqxx exp −

y

dy⬘m共y⬘兲dy⬘/vF

0

冊冉 冊
1
1

Conduction Band

,

共6兲

E (b)

Conduction Band

EF

EF
Valence Band

Γa

k

Γb

Valence Band

Γa

k

Γb

FIG. 3. 共Color online兲 Electronic dispersion between two
boundary Kramers degenerate points ⌫a = 0 and ⌫b = ␲ / a. In 共a兲
the number of surface states crossing the Fermi energy EF is
even, whereas in 共b兲 it is odd. An odd number of crossings
leads to topologically protected metallic boundary states.

NR − NL = ⌬n,

with E共qx兲 = បvFqx. This band of states intersects the
Fermi energy EF with a positive group velocity dE / dqx
= បvF and defines a right moving chiral edge mode.
In the 1980s related ideas were applied to narrow gap
semiconductors, which can be modeled using a 3D massive Dirac Hamiltonian 共Volkov and Pankratov, 1985;
Fradkin, Dagotto, and Boyanovsky, 1986兲. An interface
where the Dirac mass changes sign is associated with
gapless 2D Dirac fermion states. These share some similarities with the surface states of a 3D topological insulator, but as we shall see in Sec. IV.A there is a fundamental difference. In a separate development, Kaplan
共1992兲 showed that in lattice quantum chromodynamics
four-dimensional 共4D兲 chiral fermions could be simulated on a five-dimensional lattice by introducing a similar domain wall. This provided a method for circumventing the doubling theorem 共Nielssen and Ninomiya,
1983兲, which prevented the simulation of chiral fermions
on a 4D lattice. Quantum Hall edge states and surface
states of a topological insulator evade similar doubling
theorems.
The chiral edge states in the quantum Hall effect can
be seen explicitly by solving the Haldane model in a
semi-infinite geometry with an edge at y = 0. Figure 2共b兲
shows the energy levels as a function of the momentum
kx along the edge. The solid regions show the bulk conduction and valence bands, which form continuum states
and show the energy gap near K and K⬘. A single band,
describing states bound to the edge, connects the valence band to the conduction band with a positive group
velocity.
By changing the Hamiltonian near the surface the dispersion of the edge states can be modified. For instance,
E共qx兲 could develop a kink so that the edge states intersect EF three times—twice with a positive group velocity
and once with a negative group velocity. The difference,
NR − NL, between the number of right and left moving
modes, however, cannot change and is determined by
the topological structure of the bulk states. This is summarized by the bulk-boundary correspondence,
Rev. Mod. Phys., Vol. 82, No. 4, October–December 2010

E (a)

共7兲

where ⌬n is the difference in the Chern number across
the interface.
C. Z2 topological insulator

Since the Hall conductivity is odd under T, the topologically nontrivial states described in Sec. II.B.3 can
only occur when T symmetry is broken. However, the
spin-orbit interaction allows a different topological class
of insulating band structures when T symmetry is unbroken 共Kane and Mele, 2005a兲. The key to understanding
this new topological class is to examine the role of T
symmetry for spin 1 / 2 particles.
T symmetry is represented by an antiunitary operator
⌰ = exp共i␲Sy / ប兲K, where Sy is the spin operator and K is
complex conjugation. For spin 1 / 2 electrons, ⌰ has the
property ⌰2 = −1. This leads to an important constraint,
known as Kramers’ theorem, which all eigenstates of a T
invariant Hamiltonian are at least twofold degenerate.
This follows because if a nondegenerate state 兩␹典 existed
then ⌰兩␹典 = c兩␹典 for some constant c. This would mean
⌰2兩␹典 = 兩c兩2兩␹典, which is not allowed because 兩c兩2
⫽ −1. In the absence of spin-orbit interactions, Kramers’
degeneracy is simply the degeneracy between up and
down spins. In the presence of spin-orbit interactions,
however, it has nontrivial consequences.
A T invariant Bloch Hamiltonian must satisfy
⌰H共k兲⌰−1 = H共− k兲.

共8兲

One can classify the equivalence classes of Hamiltonians
satisfying this constraint that can be smoothly deformed
without closing the energy gap. The TKNN invariant is
n = 0, but there is an additional invariant with two possible values, ␯ = 0 or 1 共Kane and Mele, 2005b兲. The fact
that there are two topological classes can be understood
by appealing to the bulk-boundary correspondence.
In Fig. 3 we plot analogous to Fig. 2 the electronic
states associated with the edge of a T invariant 2D insulator as a function of the crystal momentum along the
edge. Only half of the Brillouin zone 0 ⬍ kx ⬍ ␲ / a is
shown because T symmetry requires that the other half
−␲ / a ⬍ k ⬍ 0 is a mirror image. As in Fig. 2, the shaded
regions depict the bulk conduction and valence bands

3050

M. Z. Hasan and C. L. Kane: Colloquium: Topological insulators

separated by an energy gap. Depending on the details of
the Hamiltonian near the edge there may or may not be
states bound to the edge inside the gap. If they are
present, however, then Kramers’ theorem requires they
are twofold degenerate at the T invariant momenta kx
= 0 and ␲ / a 共which is the same as −␲ / a兲. Away from
these special points, labeled ⌫a,b in Fig. 3, a spin-orbit
interaction will split the degeneracy. There are two ways
the states at kx = 0 and ␲ / a can connect. In Fig. 3共a兲 they
connect pairwise. In this case the edge states can be
eliminated by pushing all of the bound states out of the
gap. Between kx = 0 and ␲ / a, the bands intersect EF an
even number of times. In contrast, in Fig. 3共b兲 the edge
states cannot be eliminated. The bands intersect EF an
odd number of times.
Which of these alternatives occurred depend on the
topological class of the bulk band structure? Since each
band intersecting EF at kx has a Kramers partner at −kx,
the bulk-boundary correspondence relates the number
NK of Kramers pairs of edge modes intersecting EF to
the change in the Z2 invariants across the interface,
NK = ⌬␯ mod 2.

共9兲

We conclude that a 2D topological insulator has topologically protected edge states. These form a unique 1D
conductor, whose properties will be discussed in Sec. III.
The above considerations can be generalized to 3D topological insulators, discussed in Sec. IV, which have
protected surface states.
There are several mathematical formulations of the Z2
invariant ␯ 共Kane and Mele, 2005b; Fu and Kane, 2006,
2007; Fukui and Hatsugai, 2007; Moore and Balents,
2007; Fukui, Fujiwara, and Hatsugai, 2008; Qi, Hughes,
and Zhang, 2008; Roy, 2009a; Wang, Qi, and Zhang,
2010兲. One approach 共Fu and Kane, 2006兲 is to define a
unitary matrix wmn共k兲 = 具um共k兲兩⌰兩un共−k兲典 built from the
occupied Bloch functions 兩um共k兲典. Since ⌰ is antiunitary
and ⌰2 = −1, wT共k兲 = −w共−k兲. There are four special
points ⌳a in the bulk 2D Brillouin zone where k and −k
coincide, so w共⌳a兲 is antisymmetric. The determinant of
an antisymmetric matrix is the square of its Pfaffian,
which allows us to define ␦a = Pf关w共⌳a兲兴 / 冑Det关w共⌳a兲兴
= ± 1. Provided 兩um共k兲典 is chosen continuously throughout the Brillouin zone 共which is always possible兲, the
branch of the square root can be specified globally, and
the Z2 invariant is
4

共− 1兲 = 兿 ␦a .
␯

共10兲

a=1

This formulation can be generalized to 3D topological
insulators and involves the eight special points in the 3D
Brillouin zone.
The calculation of ␯ is simpler if the crystal has extra
symmetry. For instance, if the 2D system conserves the
perpendicular spin Sz, then the up and down spins have
independent Chern integers n↑, n↓. T symmetry requires
Rev. Mod. Phys., Vol. 82, No. 4, October–December 2010

n↑ + n↓ = 0, but the difference n␴ = 共n↑ − n↓兲 / 2 defines a
quantized spin Hall conductivity 共Sheng et al., 2006兲. The
Z2 invariant is then simply

␯ = n␴ mod 2.

共11兲

While n↑, n↓ lose their meaning when Sz nonconserving
terms 共which are inevitably present兲 are added, ␯ retains
its identity.
If the crystal has inversion symmetry, there is another
shortcut to computing ␯ 共Fu and Kane, 2007兲. At the
special points ⌳a the Bloch states um共⌳a兲 are also parity
eigenstates with eigenvalue ␰m共⌳a兲 = ± 1. The Z2 invariant then simply follows from Eq. 共10兲 with

␦a = 兿 ␰m共⌳a兲,

共12兲

m

where the product is over the Kramers pairs of occupied
bands. This has proven useful for identifying topological
insulators from band-structure calculations 共Fu and
Kane, 2007; Teo, Fu, and Kane, 2008; Guo and Franz,
2009; Zhang, Liu, et al., 2009; Pesin and Balents, 2010兲.
D. Topological superconductor, Majorana fermions

Considerations of topological band theory can also be
used to topologically classify superconductors. This is a
subject that has seen fascinating recent theoretical developments 共Roy, 2008; Schnyder et al., 2008; Kitaev,
2009; Qi, Hughes, et al., 2009兲. We give an introduction
that focuses on the simplest model superconductors. The
more general case will be touched on at the end. This
section will provide the conceptual basis for topological
superconductors and explain the emergence of Majorana fermions in superconducting systems. It will also
provide background for Sec. V.B, where we discuss Majorana states in superconductor-topological insulator
structures along with possible applications to topological
quantum computing.
1. Bogoliubov–de Gennes theory

In the BCS mean-field theory of a superconductor the
Hamiltonian for a system of spinless electrons may be
written in the form 共de Gennes, 1966兲,
H − ␮N =

冉 冊

c
1
兺 共c† c−k兲HBdG共k兲 c†k ,
2 k k
−k

共13兲

where ck† is an electron creation operator and HBdG is a
2 ⫻ 2 block matrix, which in Nambu’s notation may be
written in terms of Pauli matrices ␶ជ as
HBdG共k兲 = 关H0共k兲 − ␮兴␶z + ⌬1共k兲␶x + ⌬2共k兲␶y .

共14兲

Here, H0共k兲 is the Bloch Hamiltonian in the absence of
superconductivity and ⌬ = ⌬1 + i⌬2 is the BCS mean-field
pairing potential, which for spinless particles must have
odd parity, ⌬共−k兲 = −⌬共k兲. For a uniform system the excitation spectrum of a superconductor is given by the
eigenvalues of HBdG, which exhibit a superconducting
energy gap. More generally, for spatially dependent H0

M. Z. Hasan and C. L. Kane: Colloquium: Topological insulators
(a)

1D T - SC
(b)

∆
0
−∆

(d)

2D T - SC
Φ

(c)
∆

ΓE

†

†

Γ−E = Γ E

0

Γ0 = Γ 0

(e)
ΓE
†
Γ−E=Γ E

0
−∆
0

k

FIG. 4. 共Color online兲 Boundary states for a topological superconductor 共TSC兲. 共a兲 A 1D superconductor with bound states
at its ends. The end state spectrum for 共b兲 an ordinary 1D
superconductor and 共c兲 a 1D topological superconductor. 共d兲 A
topological 2D superconductor with 共e兲 a chiral Majorana edge
mode. 共c兲 A vortex with flux ⌽ = h / 2e is associated with a zero
mode.

and ⌬ the Schrödinger equation associated with HBdG is
known as the Bogoliubov–de Gennes 共BdG兲 equation.
Since Eq. 共13兲 has c and c† on both sides there is an
inherent redundancy built into the BdG Hamiltonian.
For ⌬ = 0, HBdG includes two copies of H0 with opposite
sign. More generally, HBdG has an intrinsic particle-hole
symmetry expressed by
⌶HBdG共k兲⌶−1 = − HBdG共− k兲,

共15兲

where the particle-hole operator ⌶ = ␶xK satisfies ⌶2
= +1. Equation 共15兲 follows from H0共−k兲 = H0共k兲ⴱ and
the odd parity of the real ⌬共k兲. It follows that every
eigenstate of HBdG with energy E has a partner at −E.
These two states are redundant because the Bogoliubov
†
quasiparticle operators associated with them satisfy ⌫E
= ⌫−E. Thus, creating a quasiparticle in state E has the
same effect as removing one from state −E.
The particle-hole symmetry constraint 共15兲 has a similar structure to the time-reversal constraint in Eq. 共8兲, so
it is natural to consider the classes of BdG Hamiltonians
that can be continuously deformed into one another
without closing the energy gap. In the simplest case,
spinless fermions, the classification can be shown to be
Z2 in one dimension and Z in two dimensions. As in Sec.
II.C, this can be most easily understood by appealing to
the bulk-boundary correspondence.
2. Majorana fermion boundary states

At the end of a 1D superconductor 共Kitaev, 2000兲
there may or may not be discrete states within the energy gap that are bound to the end 关Figs. 4共a兲–4共c兲兴. If
they are present, then every state at +E has a partner at
−E. Such finite-energy pairs are not topologically protected because they can simply be pushed out of the
energy gap. However, a single unpaired bound state at
E = 0 is protected because it cannot move away from E
= 0. The presence or absence of such a zero mode is
determined by the Z2 topological class of the bulk 1D
superconductor.
The Bogoliubov quasiparticle states associated with
the zero modes are fascinating objects 共Kitaev, 2000;
Rev. Mod. Phys., Vol. 82, No. 4, October–December 2010

3051

Read and Green, 2000; Ivanov, 2001; Stern, von Oppen,
and Mariani, 2004; Nayak et al., 2008兲. Due to the
particle-hole redundancy the quasiparticle operators satisfy ⌫0 = ⌫†0. Thus, a quasiparticle is its own antiparticle—
the defining feature of a Majorana fermion. A Majorana
fermion is essentially half of an ordinary Dirac fermion.
Due to the particle-hole redundancy, a single fermionic
state is associated with each pair of ±E energy levels.
The presence or absence of a fermion in this state defines a two-level system with energy splitting E. Majorana zero modes must always come in pairs 共for instance, a 1D superconductor has two ends兲, and a well
separated pair defines a degenerate two-level system,
whose quantum state is stored nonlocally. This has profound implications, which we return to in Sec. V.B when
discussing the proposal of Kitaev 共2003兲 to use these
properties for quantum information processing.
In two dimensions the integer classification Z gives the
number of chiral Majorana edge modes 关Figs. 4共d兲 and
4共e兲兴, which resemble chiral modes in the quantum Hall
effect but for the particle-hole redundancy. A spinless
superconductor with px + ipy symmetry is the simplest
model 2D topological superconductor. Such superconductors will also exhibit Majorana bound states at the
core of vortices 共Caroli, de Gennes, and Matricon, 1964;
Volovik, 1999; Read and Green, 2000兲. This may be understood by considering the vortex to be a hole in the
superconductor circled by an edge mode 关Fig. 4共d兲兴.
When the flux in the hole is h / 2e the edge modes are
quantized such that one state is exactly at E = 0.
Majorana fermions have been studied in particle physics for decades but have not been definitively observed
共Majorana, 1937; Wilczek, 2009兲. A neutrino might be a
Majorana fermion. Efforts to observe certain lepton
number violating neutrinoless double ␤ decay processes
may resolve that issue 共Avignone, Elliott, and Engel,
2008兲. In condensed-matter physics, Majorana fermions
can arise due to a paired condensate that allows a pair of
fermionic quasiparticles to “disappear” into the condensate. They have been predicted in a number of physical
systems related to the spinless px + ipy superconductor,
including the Moore-Read state of the ␯ = 5 / 2 quantum
Hall effect 共Moore and Read, 1991; Greiter, Wen, and
Wilczek, 1992; Read and Green, 2000兲, Sr2RuO4 共Das
Sarma, Nayak, and Tewari, 2006兲, cold fermionic atoms
near a Feshbach resonance 共Gurarie, Radzihovsky, and
Andreev, 2005; Tewari et al., 2007兲, and 2D structures
that combine superconductivity, magnetism, and strong
spin-orbit coupling 共Lee, 2009; Sato and Fujimoto, 2009;
Sau et al., 2010兲. In Sec. V.B we discuss the prospect for
creating Majorana fermion states at interfaces between
topological insulators and ordinary superconductors 共Fu
and Kane, 2008兲.
3. Periodic Table

Topological insulators and superconductors fit together into a rich and elegant mathematical structure
that generalizes the notions of topological band theory
described above 共Schnyder et al., 2008; Kitaev, 2009;

3052

M. Z. Hasan and C. L. Kane: Colloquium: Topological insulators

TABLE I. Periodic table of topological insulators and superconductors. The ten symmetry classes are labeled using the notation
of Altland and Zirnbauer 共1997兲 共AZ兲 and are specified by presence or absence of T symmetry ⌰, particle-hole symmetry ⌶, and
chiral symmetry ⌸ = ⌶⌰. ±1 and 0 denote the presence and absence of symmetry, with ±1 specifying the value of ⌰2 and ⌶2. As
a function of symmetry and space dimensionality d, the topological classifications 共Z, Z2, and 0兲 show a regular pattern that repeats
when d → d + 8.
Symmetry

d

AZ

⌰

⌶

⌸

1

2

3

4

5

6

7

8

A
AIII

0
0

0
0

0
1

0
Z

Z
0

0
Z

Z
0

0
Z

Z
0

0
Z

Z
0

AI
BDI
D
DIII
AII
CII
C
CI

1
1
0
−1
−1
−1
0
1

0
1
1
1
0
−1
−1
−1

0
1
0
1
0
1
0
1

0
Z
Z2
Z2
0
Z
0
0

0
0
Z
Z2
Z2
0
Z
0

0
0
0
Z
Z2
Z2
0
Z

Z
0
0
0
Z
Z2
Z2
0

0
Z
0
0
0
Z
Z2
Z2

Z2
0
Z
0
0
0
Z
Z2

Z2
Z2
0
Z
0
0
0
Z

Z
Z2
Z2
0
Z
0
0
0

Schnyder et al., 2009; Ryu et al., 2010兲. The classes of
equivalent Hamiltonians are determined by specifying
the symmetry class and the dimensionality. The symmetry class depends on the presence or absence of T symmetry 共8兲 with ⌰2 = ± 1 and/or particle-hole symmetry
共15兲 with ⌶2 = ± 1. There are ten distinct classes, which
are closely related to the classification of random matrices of Altland and Zirnbauer 共1997兲. The topological
classifications, given by Z, Z2, or 0, show a regular pattern as a function of symmetry class and dimensionality
and can be arranged into the Periodic Table of topological insulators and superconductors shown in Table I.
The quantum Hall state 共class A, no symmetry; d = 2兲,
the Z2 topological insulators 共class AII, ⌰2 = −1; d = 2 , 3兲,
and the Z2 and Z topological superconductors 共class D,
⌶2 = 1; d = 1 , 2兲 described above are entries in the Periodic Table. There are also other nontrivial entries describing different topological superconducting and superfluid phases. Each nontrivial phase is predicted via
the bulk-boundary correspondence to have gapless
boundary states. One notable example is superfluid
3
HeB 共Volovik, 2003; Roy, 2008; Schnyder et al., 2008;
Nagato, Higashitani, and Nagai, 2009; Qi, Hughes, et al.,
2009; Volovik, 2009兲, in 共class DIII, ⌰2 = −1, ⌶2 = +1; d
= 3兲 which has a Z classification along with gapless 2D
Majorana fermion modes on its surface. A generalization of the quantum Hall state introduced by Zhang and
Hu 共2001兲 corresponds to the d = 4 entry in class A or
AII. There are also other entries in physical dimensions
that have yet to be filled by realistic systems. The search
is on to discover such phases.
III. QUANTUM SPIN HALL INSULATOR

The 2D topological insulator is known as a quantum
spin Hall insulator. This state was originally theorized to
Rev. Mod. Phys., Vol. 82, No. 4, October–December 2010

exist in graphene 共Kane and Mele, 2005a兲 and in 2D
semiconductor systems with a uniform strain gradient
共Bernevig and Zhang, 2006兲. It was subsequently predicted to exist 共Bernevig, Hughes, and Zhang, 2006兲 and
was then observed 共König et al., 2007兲 in HgCdTe quantum well structures. In Sec. III.A we introduce the physics of this state in the model graphene system and describe its novel edge states. Section III.B reviews the
experiments, which have also been the subject of the
review article by König et al. 共2008兲.

A. Model system: Graphene

In Sec. II.B.2 we argued that the degeneracy at the
Dirac point in graphene is protected by inversion and T
symmetry. That argument ignored the spin of the electrons. The spin-orbit interaction allows a new mass term
in Eq. 共3兲 with respect to all of graphene’s symmetries.
In the simplest picture, the intrinsic spin-orbit interaction commutes with the electron spin Sz, so the Hamiltonian decouples into two independent Hamiltonians for
the up and down spins. The resulting theory is simply
two copies of the model of Haldane 共1988兲 with opposite
signs of the Hall conductivity for up and down spins.
This does not violate T symmetry because time reversal
flips both the spin and ␴xy. In an applied electric field,
the up and down spins have Hall currents that flow in
opposite directions. The Hall conductivity is thus zero,
but there is a quantized spin Hall conductivity, defined
s
s
by J↑x − J↓x = ␴xy
Ey with ␴xy
= e / 2␲—a quantum spin Hall
effect. Related ideas were mentioned in earlier work on
the planar state of 3He films 共Volovik and Yakovenko,
1989兲. Since it is two copies of a quantum Hall state, the
quantum spin Hall state must have gapless edge states
共Fig. 5兲.

M. Z. Hasan and C. L. Kane: Colloquium: Topological insulators

Conduction Band

E
Conventional
ν=0
Insulator

(a)

EF

(b)

Quantum spin
Hall insulator ν=1

Valence Band
−π /a

0

k −π /a

FIG. 5. 共Color online兲 Edge states in the quantum spin Hall
insulator 共QSHI兲. 共a兲 The interface between a QSHI and an
ordinary insulator. 共b兲 The edge state dispersion in the
graphene model in which up and down spins propagate in opposite directions.

3053

The edge states are similarly protected from the effects of weak electron interactions, though for strong
interactions the Luttinger liquid effects lead to a magnetic instability 共Wu, Bernevig, and Zhang, 2006; Xu and
Moore, 2006兲. This strong interacting phase is interesting
because it will exhibit charge e / 2 quasiparticles similar
to solitons in the model of Su, Schrieffer, and Heeger
共1979兲. For sufficiently strong interactions similar fractionalization could be observed by measuring shot noise
in the presence of magnetic impurities 共Maciejko et al.,
2009兲 or at a quantum point contact 共Teo and Kane,
2009兲.

B. HgTeÕ CdTe quantum well structures

The above discussion was predicated on the conservation of spin Sz. This is not a fundamental symmetry,
though, and spin nonconserving processes—present in
s
. This
any real system—invalidate the meaning of ␴xy
brings into question theories that relied on spin consers
共Volovik and
vation to predict an integer quantized ␴xy
Yakovenko, 1989; Bernevig and Zhang, 2006; Qi, Wu,
and Zhang, 2006兲, as well as the influential theory of the
共nonquantized兲 spin Hall insulator 共Murakami, Nagaosa,
and Zhang, 2004兲. Kane and Mele 共2005a兲 showed that
due to T symmetry the edge states in the quantum spin
Hall insulator are robust even when spin conservation is
violated because their crossing at k = 0 is protected by
the Kramers degeneracy discussed in Sec. II.C. This established the quantum spin Hall insulator as a topological phase.
The quantum spin Hall edge states have the important
“spin filtered” property that the up spins propagate in
one direction, while the down spins propagate in the
other. Such edge states were later termed “helical” 共Wu,
Bernevig, and Zhang, 2006兲, in analogy with the correlation between spin and momentum of a particle known
as helicity. They form a unique 1D conductor that is
essentially half of an ordinary 1D conductor. Ordinary
conductors, which have up and down spins propagating
in both directions, are fragile because the electronic
states are susceptible to Anderson localization in the
presence of weak disorder 共Anderson, 1958; Lee and
Ramakrishnan, 1985兲. By contrast, the quantum spin
Hall edge states cannot be localized even for strong disorder. To see this, imagine an edge that is disordered in
a finite region and perfectly clean outside that region.
The exact eigenstates can be determined by solving the
scattering problem relating incoming waves to those reflected from and transmitted through the disordered region. Kane and Mele 共2005a兲 showed that the reflection
amplitude is odd under T—roughly because it involves
flipping the spin. It follows that unless T symmetry is
broken, an incident electron is transmitted perfectly
across the disordered region. Thus, eigenstates at any
energy are extended, and at temperature T = 0 the edge
state transport is ballistic. For T ⬎ 0 inelastic backscattering processes are allowed, which will, in general,
lead to a finite conductivity.
Rev. Mod. Phys., Vol. 82, No. 4, October–December 2010

Graphene is made out of carbon—a light element
with a weak spin-orbit interaction. Though there is disagreement on its absolute magnitude 共HuertasHernando, Guinea, and Brataas, 2006; Min et al., 2006;
Boettger and Trickey, 2007; Yao et al., 2007; Gmitra et
al., 2009兲, the energy gap in graphene is likely to be
small. Clearly, a better place to look for this physics
would be in materials with strong spin-orbit interactions,
made from heavy elements near the bottom of the Periodic Table. To this end, Bernevig, Hughes, and Zhang
共2006兲 共BHZ兲 had the idea to consider quantum well
structures of HgCdTe. This paved the way to the experimental discovery of the quantum spin Hall insulator
phase.
Hg1−xCdxTe is a family of semiconductors with strong
spin-orbit interactions 共Dornhaus and Nimtz, 1983兲;
CdTe has a band structure similar to other semiconductors. The conduction-band-edge states have an s-like
symmetry, while the valence-band-edge states have a
p-like symmetry. In HgTe, the p levels rise above the s
levels, leading to an inverted band structure. BHZ considered a quantum well structure where HgTe is sandwiched between layers of CdTe. When the thickness of
the HgTe layer is d ⬍ dc = 6.3 nm the 2D electronic states
bound to the quantum well have the normal band order.
For d ⬎ dc, however, the 2D bands invert. BHZ showed
that the inversion of the bands as a function of increasing d signals a quantum phase transition between the
trivial insulator and the quantum spin Hall insulator.
This can be understood simply in the approximation that
the system has inversion symmetry. In this case, since the
s and p states have opposite parity the bands will cross
each other at dc without an avoided crossing. Thus, the
energy gap at d = dc vanishes. From Eq. 共12兲, the change
in the parity of the valence-band-edge state signals a
phase transition in which the Z2 invariant ␯ changes.
Within a year of the theoretical proposal the
Würzburg group, led by Laurens Molenkamp, made the
devices and performed transport experiments that
showed the first signature of the quantum spin Hall insulator. König et al. 共2007兲 measured the electrical conductance due to the edge states. The low-temperature
ballistic edge state transport can be understood within a
simple Landauer-Büttiker 共Büttiker, 1988兲 framework in

3054

M. Z. Hasan and C. L. Kane: Colloquium: Topological insulators

(a)

(b)
CdTe
HgTe

Normal

Inverted

s

p

E

p

6.3 nm

s

(a)

R14,23 (Ω)

k
L

G = .3 e2/h
G = 2 e2/h

0

Γ2

Γ4

Γ1

Γ2

w

Vg-Vthr (V)

FIG. 6. 共Color online兲 Experiments on HgTe/CdTe quantum
wells. 共a兲 Quantum well structure. 共b兲 As a function of layer
thickness d the 2D quantum well states cross at a band inversion transition. The inverted state is the QSHI, which has helical edge states 共c兲 that have a nonequilibrium population determined by the leads. 共d兲 Experimental two terminal
conductance as a function of a gate voltage that tunes EF
through the bulk gap. Sample I, with d ⬍ dc, shows insulating
behavior, while samples III and IV show quantized transport
associated with edge states. Adapted from König et al., 2007.

which the edge states are populated according to the
chemical potential of the lead that they emanate from.
This leads to a quantized conductance e2 / h associated
with each set of edge states. Figure 6共d兲 shows the resistance measurements for a series of samples as a function
of a gate voltage which tunes the Fermi energy through
the bulk energy gap. Sample I is a narrow quantum well
that has a large resistance in the gap. Samples II–IV are
wider wells in the inverted regime. Samples III and IV
exhibit a conductance 2e2 / h associated with the top and
bottom edges. Samples III and IV have the same length
L = 1 ␮m but different widths w = 0.5 and 1 ␮m, indicating that transport is at the edge. Sample II 共L = 20 ␮m兲
showed finite temperature scattering effects. These experiments convincingly demonstrate the existence of the
edge states of the quantum spin Hall insulator. Subsequent experiments have established the inherently nonlocal electronic transport in the edge states 共Roth et al.,
2009兲.
IV. 3D TOPOLOGICAL INSULATORS

In the summer of 2006 three theoretical groups independently discovered that the topological characterization of the quantum spin Hall insulator state has a natural generalization in three dimensions 共Fu, Kane, and
Mele, 2007; Moore and Balents, 2007; Roy, 2009b兲.
Moore and Balents 共2007兲 coined the term “topological
insulator” to describe this electronic phase. Fu, Kane,
and Mele 共2007兲 established the connection between the
bulk topological order and the presence of unique conRev. Mod. Phys., Vol. 82, No. 4, October–December 2010

EF
kx

(b)

E
(c)

FIG. 7. 共Color online兲 Fermi circles in the surface Brillouin
zone for 共a兲 a weak topological insulator and 共b兲 a strong topological insulator. 共c兲 In the simplest strong topological insulator the Fermi circle encloses a single Dirac point.

eV

QSHI

Γ1

Γ3

d

(d)

E

V

ky
Γ4
kx

d

CdTe

(c)

ky
Γ3

ducting surface states. Soon after, this phase was predicted in several real materials 共Fu and Kane, 2007兲, including Bi1−xSbx as well as strained HgTe and ␣-Sn. In
2008, Hsieh et al. 共2008兲 reported the experimental discovery of the first 3D topological insulator in Bi1−xSbx.
In 2009 second-generation topological insulators, including Bi2Se3, which has numerous desirable properties,
were identified experimentally 共Xia, Qian, Hsieh, Wray,
et al., 2009兲 and theoretically 共Xia, Qian, Hsieh, Wray, et
al., 2009; Zhang, Liu, et al., 2009兲. In this section we
review these developments.
A. Strong and weak topological insulators

A 3D topological insulator is characterized by four Z2
topological invariants 共␯0 ; ␯1␯2␯3兲 共Fu, Kane, and Mele,
2007; Moore and Balents, 2007; Roy, 2009b兲. They can
be most easily understood by appealing to the bulkboundary correspondence, discussed in Sec. II.C. The
surface states of a 3D crystal can be labeled with a 2D
crystal momentum. There are four T invariant points
⌫1,2,3,4 in the surface Brillouin zone, where surface
states, if present, must be Kramers degenerate 关Figs. 7共a兲
and 7共b兲兴. Away from these special points, the spin-orbit
interaction will lift the degeneracy. These Kramers degenerate points therefore form 2D Dirac points in the
surface band structure 关Fig. 7共c兲兴. The interesting question is how the Dirac points at the different T invariant
points connect to each other. Between any pair ⌫a and
⌫b, the surface-state structure will resemble either Fig.
3共a兲 or 3共b兲. This determines whether the surface Fermi
surface intersects a line joining ⌫a to ⌫b an even or an
odd number of times. If it is odd, then the surface states
are topologically protected. Which of these two alternatives occurred is determined by the four bulk Z2 invariants.
The simplest nontrivial 3D topological insulators may
be constructed by stacking layers of the 2D quantum
spin Hall insulator. This is analogous to a similar construction for 3D integer quantum Hall states 共Kohmoto,
Halperin, and Wu, 1992兲. The helical edge states of the
layers then become anisotropic surface states. A possible surface Fermi surface for weakly coupled layers
stacked along the y direction is shown in Fig. 7共a兲. In this
figure a single surface band intersects the Fermi energy
between ⌫1 and ⌫2 and between ⌫3 and ⌫4, leading to the
nontrivial connectivity in Fig. 3共b兲. This layered state is
referred to as a weak topological insulator and has ␯0

3055

M. Z. Hasan and C. L. Kane: Colloquium: Topological insulators

= 0. The indices 共␯1␯2␯3兲 can be interpreted as Miller indices describing the orientation of the layers. Unlike the
2D helical edge states of a single layer, T symmetry does
not protect these surface states. Though the surface
states must be present for a clean surface, they can be
localized in the presence of disorder. Interestingly, however, a line dislocation in a weak topological insulator is
associated with protected 1D helical edge states 共Ran,
Zhang, and Vishwanath, 2009兲.
␯0 = 1 identifies a distinct phase, called a strong topological insulator, which cannot be interpreted as a descendent of the 2D quantum spin Hall insulator. ␯0 determines whether an even or an odd number of Kramers
points is enclosed by the surface Fermi circle. In a strong
topological insulator the surface Fermi circle encloses an
odd number of Kramers degenerate Dirac points. The
simplest case, with a single Dirac point 关Figs. 7共b兲 and
7共c兲兴, can be described by the Hamiltonian

ជ,
Hsurface = − iបvF␴
ជ ·ⵜ

共16兲

where ␴
ជ characterizes the spin. 共For a surface with a
mirror plane, symmetry requires Sជ ⬀ ẑ ⫻ ␴
ជ .兲
The surface electronic structure of a topological insulator is similar to graphene, except rather than having
four Dirac points 共2 valley⫻ 2 spin兲 there is just a single
Dirac point. This appears to violate the fermion doubling theorem 共Nielssen and Ninomiya, 1983兲 discussed
in Sec. II.B.2. The resolution is that the partner Dirac
points reside on opposite surfaces.
The surface states of a strong topological insulator
form a unique 2D topological metal 共Fu and Kane, 2007;
Fu, Kane, and Mele, 2007兲 that is essentially half an ordinary metal. Unlike an ordinary metal, which has up
and down spins at every point on the Fermi surface, the
surface states are not spin degenerate. Since T symmetry
requires that states at momenta k and −k have opposite
spin, the spin must rotate with k around the Fermi surface, as shown in Fig. 7共b兲. This leads to a nontrivial
Berry phase acquired by an electron going around the
Fermi circle. T symmetry requires that this phase be 0 or
␲. When an electron circles a Dirac point, its spin rotates by 2␲, which leads to a ␲ Berry phase.
The Berry phase has important consequences for the
behavior in a magnetic field 共to be discussed in Sec. V.A兲
and for the effects of disorder. In particular, in an ordinary 2D electron gas the electrical conductivity decreases with decreasing temperature, reflecting the tendency toward the Anderson localization in the presence
of disorder 共Lee and Ramakrishnan, 1985兲. The ␲ Berry
phase changes the sign of the weak localization correction to the conductivity leading to weak antilocalization
共Suzuura and Ando, 2002兲. In fact, the electrons at the
surface of a strong topological insulator cannot be localized even for strong disorder as long as the bulk energy
gap remains intact 共Nomura, Koshino, and Ryu, 2007兲.
In this regard, the situation is similar to the edge states
of the quantum spin Hall insulator discussed in Sec.
III.A; however, the electron motion on the surface is
diffusive rather than ballistic.
Rev. Mod. Phys., Vol. 82, No. 4, October–December 2010

(a) Pure Bismuth (x=0)

E (b) Bi1-xSbx, 0.07<x<0.22 E (c) Pure Antimony (x=1)
EF

EF
Ls
La

T

La

La
Ls

L

k

T

L

Ls

k

T

L

k

FIG. 8. 共Color online兲 Schematic representation of the band
structure of Bi1−xSbx, which evolves from semimetallic behavior for x ⬍ 0.07 to semiconducting behavior for 0.07⬍ x ⬍ 0.22
and back to semimetallic behavior for x ⬎ 0.18. The conduction
and valence bands Ls,a invert at x ⬃ 0.04.

The Dirac surface states 关Eq. 共16兲兴 can be understood
in a 3D Dirac theory 共Qi, Hughes, and Zhang, 2008兲
where the Dirac mass changes sign at the surface, analogous to Eq. 共6兲. Such domain-wall states were first discussed for Pb1−xSnxTe 共Volkov and Pankratov, 1985;
Fradkin, Dagotto, and Boyanovsky, 1986兲, which exhibits a band inversion as a function of x. An appropriate
interface where x changes was predicted to have 2D gapless states. There is an important difference between
these interface states and the surface states of a topological insulator, though, because the band inversion in
Pb1−xSnxTe occurs at four equivalent valleys. Since four
is even, PbTe and SnTe are both trivial insulators. The
interface states are not topologically protected from disorder in the sense discussed above. However, if the valleys can be split by applying uniaxial stress, then the
topological insulator can occur in the vicinity of the
band inversion transition 共Fu and Kane, 2007兲. Related
ideas were also applied to interfaces between HgTe and
CdTe 共Cade, 1985; Chang et al., 1985; Lin-Liu and Sham,
1985; Pankratov, Pakhomov, and Volkov, 1987兲. In this
case, the band inversion occurs in a single valley, but
since HgTe is a zero gap semiconductor, the surface
states are not protected. Nonetheless, if the cubic symmetry of the bulk HgTe can be lifted by applying
uniaxial stress, a gap can be introduced in HgTe, so the
HgTe-CdTe interface will have topologically protected
states 共Fu and Kane, 2007兲.
B. The first 3D topological insulator: Bi1−xSbx

The first 3D topological insulator to be identified experimentally was the semiconducting alloy Bi1−xSbx,
whose unusual surface bands were mapped in an angleresolved photoemission spectroscopy 共ARPES兲 experiment by a Princeton University group led by Hasan
共Hsieh et al., 2008兲.
Bismuth antimony alloys have long been studied for
their thermoelectric properties 共Lenoir et al., 1996兲. Pure
bismuth is a semimetal with strong spin-orbit interactions. Its band structure, shown schematically in Fig.
8共a兲, features conduction and valence bands that overlap, leading to pockets of holes near the T point in the
Brillouin zone and pockets of electrons near the three
equivalent L points. The valence and conduction bands
at the L point, derived from antisymmetric 共La兲 and
symmetric 共Ls兲 orbitals, have a small energy gap ⌬. The

3056

M. Z. Hasan and C. L. Kane: Colloquium: Topological insulators

TABLE II. Symmetry labels for the Bloch states at the 8T invariant momenta ⌳a for the five valence bands of Bi and Sb. ␦a’s are
given by Eq. 共12兲 and determine the topological class 共␯0 ; ␯1␯2␯3兲 by relations similar to Eq. 共10兲. The difference between Bi and
Sb is due to the inversion of the Ls and La bands that occurs at x ⬃ 0.04.
Bi: Class 共0;000兲
⌳a
1⌫
3L
3X
1T

Sb: Class 共1;111兲

Symmetry label
⌫+6
Ls
Xa
T−6

⌫−6
La
Xs
T+6

⌫+6
Ls
Xs
T−6

⌫+6
La
Xa
T+6

⌫+45
La
Xa
T−45

␦a

⌳a

−1
−1
−1
−1

1⌫
3L
3X
1T

states near L have a nearly linear dispersion that is well
described by a 共3 + 1兲-dimensional Dirac equation
共Wolff, 1964兲 with a small mass. These facts have been
used to explain many peculiar properties of bismuth.
Substituting bismuth with antimony changes the critical energies of the band structure 关Fig. 8共b兲兴. At an Sb
concentration of x ⬇ 0.04, the gap ⌬ between La and Ls
closes and a truly massless 3D Dirac point is realized. As
x is further increased this gap reopens with an inverted
ordering. For x ⬎ 0.07 the top of the valence band at T
moves below the bottom of the conduction band at L,
and the material becomes an insulator. Once the band at
T drops below the valence band at L, at x ⬃ 0.09, the
system is a direct-gap insulator with a massive Dirac-like
bulk bands. As x is increased further, the conduction and
valence bands remain separated, and for x ⲏ 0.22 the valence band at a different point rises above the conduction band, restoring the semimetallic state.
Since pure bismuth and pure antimony both have a
finite direct band gap, their valence bands can be topologically classified. Moreover, since they have inversion
symmetry, Eq. 共12兲 can be used to determine the topological indices. Table II shows the symmetry labels that
specify the parity of the Bloch states for the occupied
bands at the 8 T invariant points in the bulk Brillouin
zone 共Liu and Allen, 1995兲. Fu and Kane 共2007兲 used
this information to deduce that bismuth is in the trivial
共0;000兲 class while antimony is in the 共1;111兲 class. Since
the semiconducting alloy is on the antimony side of the
band inversion transition, it is predicted to inherit the
共1;111兲 class from antimony.
Charge transport experiments, which were successful
for identifying the 2D topological insulator 共König et al.,
2007兲, are problematic in 3D materials because the signature in the conductivity of the topological character of
the surface states is more subtle in three dimensions.
Moreover, it is difficult to separate the surface contribution to the conductivity from that of the bulk. ARPES is
an ideal tool for probing the topological character of the
surface states. ARPES uses a photon to eject an electron
from a crystal and then determines the surface or bulk
electronic structure from an analysis of the momentum
of the emitted electron. High-resolution ARPES performed with modulated photon energy allows for a clear
isolation of surface states from that of the bulk 3D band
structure because surface states do not disperse along a
Rev. Mod. Phys., Vol. 82, No. 4, October–December 2010

␦a

Symmetry label
⌫+6
Ls
Xa
T−6

⌫−6
La
Xs
T+6

⌫+6
Ls
Xs
T−6

⌫+6
La
Xa
T+6

⌫+45
Ls
Xa
T−45

−1
+1
−1
−1

direction perpendicular to the surface whereas the bulk
states do. Moreover, unlike in a transport experiment,
ARPES carried out in a spin resolution mode can, in
addition, measure the distribution of spin orientations
on the Fermi surface which can be used to estimate the
Berry phase on the surface. Spin sensitivity is critically
important for probing the existence of spin-momentum
locking on the surface expected as a consequence of
bulk topological order.
Experiments by Hsieh et al. 共2008兲 probed both the
bulk and surface electronic structures of Bi0.09Sb0.91 with
ARPES. Figure 9共a兲 shows the ARPES spectrum, which
can be interpreted as a map of the energy of the occupied electronic states as a function of momentum along
the line connecting ⌫¯ to M̄ in the projected surface Brillouin zone 关Fig. 9共b兲兴. Bulk energy bands associated with
the L point are observed, which reflect the nearly linear
3D Dirac-like dispersion. The same experiments observed several surface states that span the bulk gap.
The observed surface-state structure of Bi1−xSbx has
similarities with the surface states in pure Bi, which have
been studied previously 共Patthey, Schneider, and Micklitz, 1994; Agergaard et al., 2001; Ast and Höchst, 2001;
Hirahara et al., 2006; Hofmann, 2006兲. In pure Bi, two
bands emerge from the bulk band continuum near ⌫¯ to
form a central electron pocket and an adjacent hole
lobe. These two bands result from the spin splitting of a
surface state and are thus expected to be singly degenerate. In Bi1−xSbx, there are additional states near M̄,
which play a crucial role.
As explained in Sec. IV.A, Kramers’ theorem requires
surface states to be doubly degenerate at the T invariant
points ⌫¯ and each of the three equivalent M̄ points. Such
a Kramers point is indeed observed at M̄ approximately
15± 5 meV below EF. As expected for a system with
strong spin-orbit interactions, the degeneracy is lifted
away from M̄. The observed surface bands cross the
Fermi energy five times between ⌫¯ and M̄. This odd
number of crossings is analogous to Fig. 3共b兲 and indicates that these surface states are topologically protected. Accounting for the threefold rotational symmetry and mirror symmetry of the 共111兲 surface, these data
show that the surface Fermi surface encloses ⌫¯ an odd

3057

M. Z. Hasan and C. L. Kane: Colloquium: Topological insulators

EB(eV)

0.1

3D Topo. Insulator (Bi1-xSbx)
1

bulk
gap

3 4,5

2

hn

0.0

Mott spin detector

e
40 kV
e beam
accelerating optics

-0.1

0.0

(a)

0.2

0.4

0.6
-1

G (KP)

- kX (Å )

0.8

q

1.0

(a)

M (KP)

ky

G
kx

T
X

L

E
T

L
X

La
4% 7% 8%

8

x=0
x=0.1

x

Spin Polarization Distribution

Py

0.0
0.0

Berry’s Phase π
-0.2
-0.2

(b)

4

´ 80

0
0

100

200

300

T (K)

FIG. 9. 共Color online兲 Topological surface states in Bi1−xSbx:
共a兲 ARPES data on the 共111兲 surface of Bi0.9Sb0.1 which probes
the occupied surface states as a function of momentum on the
line connecting the T invariant points ⌫¯ and M̄ in the surface
Brillouin zone. Only the surface bands cross the Fermi energy
five times. This, along with further detailed ARPES results
共Hsieh et al., 2008兲, establishes that the semiconducting alloy
Bi1−xSbx is a strong topological insulator in the 共1;111兲 class.
共b兲 A schematic of the 3D Brillouin zone and its 共111兲 surface
projection. 共c兲 The resistivity of semimetallic pure Bi contrasted with the semiconducting alloy. Adapted from Hsieh et
al., 2008.

number of times, while it encloses the three equivalent
M̄ points an even number of times. This establishes
Bi1−xSbx as a strong topological insulator, with ␯0 = 1.
The data are consistent with the predicted 共1;111兲 topological class.
A distinguishing feature of topological insulator surface states is the intimate correlation between spin and
momentum they exhibit, which underlies the ␲ Berry
phase associated with the Fermi surface. Spin resolved
ARPES, shown schematically in Fig. 10共a兲, is ideally
suited to probe this physics. Experiments by Hsieh, Xia,
Wray, Qian, et al. 共2009b兲 measured the spin polarization
of the surface states. These experiments proved that the
surface states are indeed nondegenerate and strongly
spin polarized 关Fig. 10共b兲兴, providing even more decisive
evidence for their topological classification. In addition,
the spin-polarization data also established the connectivity of the surface state bands above EF 共which is inaccessible to ARPES兲, showing that bands labeled 2 and 3 in
Fig. 9共a兲 connect to form a hole pocket. Finally, they
directly mapped the spin texture of the Fermi surface,
providing the first direct evidence for the ␲ Berry phase
by showing that the spin polarization rotates by 360°
around the central Fermi surface, shown in Fig. 10共c兲.
The measurement of the handedness of this rotation
Rev. Mod. Phys., Vol. 82, No. 4, October–December 2010

1

1

0

0 Pz

M

-0.2
-0.2

6

2

LS

Bi

2
1

(c)

y’

x’

0.2
0.2

k yDeg
(Å-1 )

K

M

r (mW cm)

(b)

high

low

z

z’

z

x
y

sample

Au foil

0.0
0.0

0.2
0.2

0.4
0.4

0.6

0.6

k x (Å-1 )

0.8

0.8

1.0

1.0

1.2

1.2

-1

-1

(c)

-1

0

Px

1 0

1

Pin plane

FIG. 10. 共Color online兲 Topological spin textures: Spin resolved photoemission directly probes the nontrivial spin textures of the topological insulator surface. 共a兲 A schematic of
spin-ARPES measurement setup that was used to measure the
spin distribution on the 共111兲 surface Fermi surface of
Bi0.91Sb0.09. 共b兲 Spin orientations on the surface create a vortexlike pattern around ⌫ point. A net Berry phase ␲ is extracted from the full Fermi-surface data. 共c兲 Net polarizations
along x, y, and z directions are shown. Pz ⬃ 0 suggests that
spins lie mostly within the surface plane. Adapted from Hsieh,
Xia, Wray, Qian, et al., 2009a, 2009b and Hsieh et al., 2010.

provided even more information about the topological
structure by probing a mirror Chern number, which
agreed favorably with theory 共Teo, Fu, and Kane, 2008兲.
Spin polarized ARPES also enables a similar characterization of surface states in the metallic regime of the
Bi1−xSbx series. Pure Sb is predicted to have a topologically nontrivial valence band despite the semimetallic
band overlap. Hsieh, Xia, Wray, Qian, et al. 共2009b兲
found that the surface states of Sb carry a Berry phase
and chirality property predicted by theory 共Teo, Fu, and
Kane, 2008兲 that is unlike the conventional spin-orbit
metals such as gold, which has zero net Berry phase and
no net chirality. Additional compositions of the Bi1−xSbx
series provided further evidence for the topological
character of the surface states 共Nishide et al., 2010兲.
These results demonstrated that ARPES and spin
ARPES are powerful probes of topological order.
As discussed in Sec. IV.A the topological surface
states are expected to be robust in the presence of nonmagnetic disorder and immune from Anderson localization. The origin of this is the fact that T symmetry forbids the backscattering between Kramers pairs at k and
−k. Random alloying in Bi1−xSbx, which is not present in
other material families of topological insulators found to
date, makes this material system an ideal candidate in
which to examine the impact of disorder or random potential on topological surface states. The fact that the 2D
states are indeed protected from spin-independent scattering was established by Roushan et al. 共2009兲 by combining results from scanning tunneling spectroscopy and
spin ARPES. Figure 11 shows the analysis of the inter-

3058

M. Z. Hasan and C. L. Kane: Colloquium: Topological insulators

Spin-ARPES

FIG. 11. 共Color online兲 Absence of backscattering: Quasiparticle interference observed at the surface of Bi0.92Sb0.08 exhibits
the absence of elastic backscattering. 共a兲 Spatially resolved
conductance maps of the 共111兲 surface obtained at 0 mV over a
1000 Å ⫻ 1000 Å. 共b兲 Spin-ARPES map of the surface state
measured at the Fermi level. The spin textures from spinARPES measurements are shown with arrows. 共c兲 Fourier
transform scanning tunneling spectroscopy 共FT-STS兲 at EF. 共d兲
The joint density of states 共JDOS兲 at EF. 共e兲 The spindependent scattering probability 共SSP兲 at EF. 共f兲 Closeup of
the JDOS, FT-STS, and SSP at EF, along the ⌫-M direction.
Adapted from Hsieh, Xia, Wray, Qian, et al., 2009b and Roushan et al., 2009.

ference pattern due to scattering at the surface. Figure
11共c兲 shows the Fourier transform of the observed pattern 关Fig. 11共a兲兴, while Figs. 11共d兲 and 11共e兲 show the
joint density of states computed from the Fermi surface
关Fig. 11共b兲兴 with and without a suppression of k to −k
backscattering. The similarity between Figs. 11共c兲 and
11共e兲 shows that despite strong atomic scale disorder, k
to −k backscattering is absent. Similar conclusions have
emerged from studies of the electronic interference patterns near defects or steps on the surface in other topological insulators 共Urazhdin et al., 2004; Zhang, Cheng,
et al., 2009; Alpichshev et al., 2010兲. In graphene there is
an approximate version of this protection if the disorder
has a smooth potential which does not mix the valleys at
K and K⬘, but real graphene will become localized with
strong disorder 共Castro Neto et al., 2009兲.
Rev. Mod. Phys., Vol. 82, No. 4, October–December 2010

C. Second generation materials: Bi2Se3, Bi2Te3, and Sb2Te3

The surface structure of Bi1−xSbx was rather complicated and the band gap was rather small. This motivated
a search for topological insulators with a larger band gap
and simpler surface spectrum. A second generation of
3D topological insulator materials 共Moore, 2009兲, especially Bi2Se3, offers the potential for topologically protected behavior in ordinary crystals at room temperature
and zero magnetic field. In 2008, work by the Princeton
group used ARPES and first-principles calculations to
study the surface band structure of Bi2Se3 and observe
the characteristic signature of a topological insulator in
the form of a single Dirac cone 共Xia, Qian, Hsieh, Wray,
et al., 2009兲. Concurrent theoretical work by Zhang, Liu,
et al. 共2009兲 used electronic structure methods to show
that Bi2Se3 is just one of several new large band-gap
topological insulators. Zhang, Liu, et al. 共2009兲 also provided a simple tight-binding model to capture the single
Dirac cone observed in these materials. Detailed and
systematic surface investigations of Bi2Se3 共Hor et al.,
2009; Hsieh, Xia, Qian, Wray, et al., 2009a; Park et al.,
2010兲, Bi2Te3 共Chen et al., 2009; Hsieh, Xia, Qian, Wray,
et al., 2009a, 2009b; Xia, Qian, Hsieh, Shankar, et al.,
2009兲, and Sb2Te3 共Hsieh, Xia, Qian, Wray, et al., 2009b兲
confirmed the topological band structure of these three
materials. This also explained earlier puzzling observations on Bi2Te3 共Noh et al., 2008兲. These works showed
that the topological insulator behavior in these materials
is associated with a band inversion at k = 0, leading to the
共1;000兲 topological class. The 共1;000兲 phase observed in
the Bi2Se3 series differs from the 共1;111兲 phase in
Bi1−xSbx due to its weak topological invariant, which has
implications for the behavior of dislocations 共Ran,
Zhang, and Vishwanath, 2009兲.
Though the phase observed in the Bi2Se3 class has the
same strong topological invariant ␯0 = 1 as Bi1−xSbx,
there are three crucial differences that suggest that this
series may become the reference material for future experiments. The Bi2Se3 surface state is found from
ARPES and theory to be a nearly idealized single Dirac
cone as seen from the experimental data in Figs. 12, 13,
and 16. Second, Bi2Se3 is stoichiometric 共i.e., a pure
compound rather than an alloy such as Bi1−xSbx兲 and
hence can be prepared, in principle, at higher purity.
While the topological insulator phase is predicted to be
quite robust to disorder, many experimental probes of
the phase, including ARPES of the surface band structure, are clearer in high-purity samples. Finally and perhaps most important for applications, Bi2Se3 has a large
band gap of ⬃0.3 eV 共3600 K兲. This indicates that in its
high-purity form Bi2Se3 can exhibit topological insulator
behavior at room temperature 共Fig. 13兲 and greatly increases the potential for applications. To understand the
likely impact of these new topological insulators, an
analogy can be drawn with the early days of hightemperature cuprate superconductivity: the original cuprate superconductor LBCO was quickly superseded by
second-generation materials such as YBCO and BSCCO
for most applied and scientific purposes.

3059

Topological Insulator

Half Dirac Gas
2

DOS

ARPES DOS (arb. units)

M. Z. Hasan and C. L. Kane: Colloquium: Topological insulators

1
2

Θaxion
=π

EDirac

node

1

Γ

node

kx

background

0

(a)

ky

-0.15 -0.1 -0.05
E - ED(eV)

0.0

(b) Bi2Se3 (v0=1=Θ/π)

Room-Temperature Topological Insulators

EB (eV)

0

300K

10K

-0.2
-0.4

(c) -0.1

FIG. 12. 共Color online兲 Helical fermions: Spin-momentum
locked helical surface Dirac fermions are hallmark signatures
of topological insulators. 共a兲 ARPES data for Bi2Se3 reveal
surface electronic states with a single spin-polarized Dirac
cone. 共b兲 The surface Fermi surface exhibits a chiral lefthanded spin texture. 共c兲 Surface electronic structure of Bi2Se3
computed in the local-density approximation. The shaded regions describe bulk states, and the lines are surface states. 共d兲
Schematic of the spin-polarized surface-state dispersion in
Bi2X3 共1;000兲 topological insulators. Adapted from Xia et al.,
2008, Hsieh, Xia, Qian, Wray, et al., 2009a, and Xia, Qian,
Hsieh, Wray, et al., 2009.

All key properties of topological states have been
demonstrated for Bi2Se3 which has the simplest Dirac
cone surface spectrum and the largest band gap. In
Bi2Te3 the surface states exhibit large deviations from a
simple Dirac cone 共Fig. 14兲 due to a combination of
smaller band gap 共0.15 eV兲 and a strong trigonal potential 共Chen et al., 2009兲, which can be utilized to explore
some aspects of its surface properties 共Fu, 2009; Hasan,
Lin, and Bansil, 2009兲. The hexagonal deformation of
the surface states is confirmed by scanning tunneling microscopy 共STM兲 measurements 共Alpichshev et al., 2010兲;
Fig. 14. Speaking of applications within this class of materials, Bi2Te3 is already well known to materials scientists working on thermoelectricity. It is a commonly used
thermoelectric material in the crucial engineering regime near room temperature.
Two defining properties of topological insulators—
spin-momentum locking of surface states and ␲ Berry
phase—can be clearly demonstrated in the Bi2Se3 series.
The surface states are expected to be protected by T
symmetry which implies that the surface Dirac node
should be robust in the presence of nonmagnetic disorder but open a gap in the presence of T breaking perturbations. Magnetic impurities such as Fe or Mn on the
surface of Bi2Se3 open a gap at the Dirac point 关Figs.
15共a兲 and 15共b兲兴 共Xia et al., 2008; Hsieh, Xia, Qian, Wray,
et al., 2009a; Hor, Roushan, et al., 2010; Wray et al.,
2010兲. The magnitude of the gap is likely set by the interaction of Fe ions with the Se surface and the T breakRev. Mod. Phys., Vol. 82, No. 4, October–December 2010

0

0.1
-1

k x (Å )

(d) -0.1

0

0.1
-1

k x (Å )

(e) -0.1

0

0.1
-1

k x (Å )

FIG. 13. 共Color online兲 Room temperature topological order
in Bi2Se3: 共a兲 Crystal momentum integrated ARPES data near
Fermi level exhibit linear falloff of density of states, which
combined with the spin-resolved nature of the states suggest
that a half Fermi gas is realized on the topological surfaces. 共b兲
Spin-texture map based on spin-ARPES data suggest that the
spin chirality changes sign across the Dirac point. 共c兲 The Dirac
node remains well defined up a temperature of 300 K suggesting the stability of topological effects up to the room temperature. 共d兲 The Dirac cone measured at a temperature of 10 K.
共e兲 Full Dirac cone. Adapted from Hsieh, Xia, Qian, Wray, et
al., 2009a.

ing disorder potential introduced on the surface. Nonmagnetic disorder created via molecular absorbent NO2
or alkali atom adsorption 共K or Na兲 on the surface
leaves the Dirac node intact 关Figs. 15共c兲 and 15共d兲兴 in
both Bi2Se3 and Bi2Te3 共Hsieh, Xia, Qian, Wray, et al.,
2009a; Xia, Qian, Hsieh, Shankar, et al., 2009兲. These
results are consistent with the fact that the topological

FIG. 14. 共Color online兲 Hexagonal warping of surface states in
Bi2Te3: ARPES and STM studies of Bi2Te3 reveal a hexagonal
deformation of surface states. Fermi-surface evolution with increasing n-type doping as observed in ARPES measurements.
Adapted from Alpichshev et al., 2010.

3060

M. Z. Hasan and C. L. Kane: Colloquium: Topological insulators

k y (Å -1 )

0.2
0.0

-0.2
(a) -0.2

0.2-0.2

0.0

0.0

0.2-0.2

0.0

0.2

EB (eV)

0
-0.2
-0.4

(b) -0.1 0.0 0.1

FIG. 15. 共Color online兲 Protection by time-reversal symmetry:
Topological surface states are robust in the presence of strong
nonmagnetic disorder but open a gap in the presence of T
breaking magnetic impurities and disorder. 共a兲 Magnetic impurity such as Fe on the surface of Bi2Se3 opens a gap at the
Dirac point. The magnitude of the gap is set by the interaction
of Fe ions with the Se surface and the T breaking disorder
potential introduced on the surface. 共b兲 A comparison of surface band dispersion with and without Fe doping. 共c兲 and 共d兲
Nonmagnetic disorder created via molecular absorbent NO2 or
alkali atom adsorption 共K or Na兲 on the surface leaves the
Dirac node intact in both Bi2Se3 and Bi2Te3. Adapted from
Hsieh, Xia, Qian, Wray, et al., 2009a, Xia, Qian, Hsieh, Shankar, et al., 2009, and Wray et al., 2010.

surface states are protected by T symmetry.
Many of the interesting theoretical proposals that utilize topological insulator surfaces require the chemical
potential to lie at or near the surface Dirac point. This is
similar to the case in graphene, where the chemistry of
carbon atoms naturally locates the Fermi level at the
Dirac point. This makes its density of carriers highly
tunable by an applied electrical field and enables applications of graphene to both basic science and microelectronics. The surface Fermi level of a topological insulator depends on the detailed electrostatics of the surface
and is not necessarily at the Dirac point. Moreover, for
naturally grown Bi2Se3 the bulk Fermi energy is not
even in the gap. The observed n-type behavior is believed to be caused Se vacancies. By appropriate chemical modifications, however, the Fermi energy of both the
bulk and the surface can be controlled. This allowed
Hsieh, Xia, Qian, Wray, et al. 共2009a兲 to reach the sweet
spot in which the surface Fermi energy is tuned to the
Dirac point 共Fig. 16兲. This was achieved by doping bulk
with a small concentration of Ca, which compensates the
Se vacancies, to place the Fermi level within the bulk
band gap. The surface was hole doped by exposing the
surface to NO2 gas to place the Fermi level at the Dirac
point.
The main remaining complication with these materials, especially for experimental techniques that 共unlike
ARPES兲 do not distinguish directly between bulk and
surface states, is that they have some residual conducRev. Mod. Phys., Vol. 82, No. 4, October–December 2010

-0.1 0.0 0.1
-1
kx (Å )

-0.1 0.0 0.1

FIG. 16. 共Color online兲 Chemical gating a topological surface
to the spin-degenerate point: Topological insulator surfaces are
most interesting if the chemical potential can be placed at the
Dirac node without intercepting any bulk band. This can be
achieved in Bi2Se3 via the chemical tailoring of the surface or
using electrical gating methods. 共a兲 Evolution of surface Fermi
surface with increasing NO2 adsorption on the surface. NO2
extracts electrons from the Bi2Se3 surface leading to an effective hole doping of the material. 共b兲 Chemical gating of the
surface can be used to place the chemical potential at the spindegenerate Dirac point. Adapted from Hsieh, Xia, Qian, Wray,
et al., 2009a.

tion in the bulk from impurity or self-doping states.
Electrical transport measurements on Bi2Se3 show that
doping with a small concentration of Ca leads to insulating behavior. Figure 17共a兲 shows the resistivity of several
samples with varying Ca concentrations. For 0.002⬍ x
⬍ 0.025, the resistivity shows a sharp upturn below
100 K before saturating. The low-temperature resistivity

(a)

CB
SS
E
k
VB

FIG. 17. 共Color online兲 Electrical transport in Bi2Se3. 共a兲 Resistivity for samples of pure Bi2Se3 doped with a small concentration of Ca. Increasing the Ca concentration moves the
Fermi level from the conduction band into the gap and then to
the valence band. Samples with 0.002⬍ x ⬍ 0.0025, labeled G,
show insulating behavior below 100 K 共Checkelsky et al.,
2009兲. 共b兲 Bi2Se3 doped with Cu shows superconducting behavior below 3.8 K for x = .12. The inset shows the magnetic susceptibility which exhibits the Meissner effect. Adapted from
Hor, Williams, et al., 2010 and Wray et al., 2010.

3061

M. Z. Hasan and C. L. Kane: Colloquium: Topological insulators

is still too small to be explained by the surface states
alone. However, the low-temperature transport exhibits
interesting 2D mesoscopic effects that are not completely understood 共Checkelsky et al., 2009兲. Doping
Bi2Se3 with copper leads to a metallic state that shows
superconducting behavior 关Fig. 17共b兲兴 below 3.8 K
共Wray et al., 2009; Hor, Williams, et al., 2010兲. This has
important ramifications for some of the devices proposed in Sec. IV.

B
2
1

(a)

E

(b)
σxy =e2/2h

0
-1
-2

TI
σxy =e2/2h
(d)

(c)

E

M

M
TI

V. EXOTIC BROKEN SYMMETRY SURFACE PHASES

Now that the basic properties of topological insulators
have been established, we may ask what can be done
with them. In this section we argue that the unique properties of topological insulator surface and edge states are
most dramatic if an energy gap can be induced in them.
This can be done by breaking T symmetry with an external magnetic field 共Fu and Kane, 2007兲 or proximity to a
magnetic material 共Qi, Hughes, and Zhang, 2008兲, by
breaking gauge symmetry due to proximity to a superconductor 共Fu and Kane, 2008兲, or by an excitonic instability of two coupled surfaces 共Seradjeh, Moore, and
Franz, 2009兲. In this section we review the magnetic and
superconducting surface phases.

A. Quantum Hall effect and topological magnetoelectric effect
1. Surface quantum Hall effect

A perpendicular magnetic field will lead to Landau
levels in the surface electronic spectrum and the quantum Hall effect. The Landau levels for Dirac electrons
are special, however, because a Landau level is guaranteed to exist at exactly zero energy 共Jackiw, 1984兲. This
zero Landau level is particle-hole symmetric in the sense
that the Hall conductivity is equal and opposite when
the Landau level is full or empty. Since the Hall conductivity increases by e2 / h when the Fermi energy crosses a
Landau level the Hall conductivity is half integer quantized 共Zheng and Ando, 2002兲,

␴xy = 共n + 1/2兲e2/h.

共17兲

This physics has been demonstrated in experiments on
graphene 共Novoselov et al., 2005; Zhang et al., 2005兲.
However, there is an important difference. In graphene
Eq. 共17兲 is multiplied by 4 due to the spin and valley
degeneracy of graphene’s Dirac points, so the observed
Hall conductivity is still integer quantized. At the surface of the topological insulator there is only a single
Dirac point. Such a “fractional” integer quantized Hall
effect should be a cause for concern because the integer
quantized Hall effect is always associated with chiral
edge states, which can only be integer quantized. The
resolution is the mathematical fact that a surface cannot
have a boundary. In a slab geometry shown in Fig. 18共a兲,
the top and bottom surfaces are necessarily connected to
each other and will always be measured in parallel 共Fu
and Kane, 2007兲, doubling the 1 / 2. The top and bottom
Rev. Mod. Phys., Vol. 82, No. 4, October–December 2010

FIG. 18. 共Color online兲 Surface quantum Hall effect. 共a兲 The
Dirac spectrum is replaced by Landau levels in an orbital magnetic field. 共b兲 The top and bottom surfaces share a single chiral fermion edge mode. 共c兲 A thin magnetic film can induce an
energy gap at the surface. 共d兲 A domain wall in the surface
magnetization exhibits a chiral fermion mode.

can share a single chiral edge state, which carries the
integer quantized Hall current.
A related surface quantum Hall effect, called the
anomalous quantum Hall effect, can be induced with the
proximity to a magnetic insulator. A thin magnetic film
on the surface of a topological insulator will give rise to
a local exchange field that lifts the Kramers degeneracy
at the surface Dirac points. This introduces a mass term
m into the Dirac equation 关Eq. 共16兲兴, as in Eq. 共4兲. If the
EF is in this energy gap, there is a half integer quantized
Hall conductivity ␴xy = e2 / 2h 共Pankratov, 1987兲, as discussed in Sec. II.B.2. This can be probed in a transport
experiment by introducing a domain wall into the magnet. The sign of m depends on the direction of the magnetization. At an interface where m changes sign 关Fig.
18共d兲兴 there will be a 1D chiral edge state, analogous to
unfolding the surface in Fig. 18共b兲.

2. Topological magnetoelectric effect and axion electrodynamics

The surface Hall conductivity can also be probed
without the edge states either by optical methods or by
measuring the magnetic field produced by surface currents. This leads to an intriguing topological magnetoelectric effect 共Qi, Hughes, and Zhang, 2008; Essin,
Moore, and Vanderbilt, 2009兲. Imagine a cylindrical topological insulator with magnetically gapped surface
states and an electric field E along its axis. The azimuthal surface Hall current 共e2 / 2h兲兩E兩 leads to a
magnetic-dipole moment associated with a magnetization M = ␣E, where the magnetoelectric polarizability is
given by ␣ = e2 / 2h.
A field theory for this magnetoelectric effect can be
developed by including a ␪ term in the electromagnetic
Lagrangian, which has a form analogous to the theory of
axion electrodynamics that has been studied in particle
physics contexts 共Wilczek, 1987兲,

3062

M. Z. Hasan and C. L. Kane: Colloquium: Topological insulators

⌬L = ␪共e2/2␲h兲E · B.

共18兲

The field ␪, which is a dynamical variable in the axion
theory, is a constant ␲ in the topological insulator. Importantly, when expressed in terms of the vector potential E · B is a total derivative, so a constant ␪ has no
effect on the electrodynamics. However, a gapped interface, across which ␪ changes by ⌬␪, is associated with a
surface Hall conductivity ␴xy = ⌬␪e2 / 共2␲h兲.
As in the axion theory, the action corresponding to
Eq. 共18兲 is invariant under ␪ → ␪ + 2␲. Physically, this reflects the fact that an integer quantum Hall state with
␴xy = ne2 / h can exist at the surface without changing the
bulk properties 共Essin, Moore, and Vanderbilt, 2009兲.
This resembles a similar ambiguity in the electric polarization. Qi, Hughes, and Zhang 共2008兲 showed that since
E · B is odd under T, only ␪ = 0 or ␲ are consistent with T
symmetry, so ␪ is quantized. By computing the magnetoelectric response perturbatively, ␪ can be computed in
a manner similar to the Kubo formula calculation of ␴xy.
␪ / ␲ is identical to ␯0, the invariant characterizing a
strong topological insulator.
Observation of the surface currents associated with
this magnetoelectric effect will be an important complement to the ARPES experiments. It should be emphasized, however, that despite the topologically quantized
status of ␪, the surface currents are not quantized the
way edge state transport currents are quantized in the
quantum Hall effect. The surface currents are bound
currents, which must be distinguished from other bound
currents that may be present. Nonetheless, it may be
possible to account for such effects, and signatures of ␪
will be interesting to observe. Qi, Li, et al. 共2009兲 pointed
out that a consequence of a nonzero surface ␴xy is that
an electric charge outside the surface gives rise to a pattern of surface currents that produces a magnetic field
the same as that of an image magnetic monopole.
B. Superconducting proximity effect

Combining topological insulators with ordinary superconductors leads to a correlated interface state that,
such as a topological superconductor, is predicted to
host Majorana fermion excitations. In this section we
begin by reviewing the properties of Majorana fermion
excitations and the proposal by Kitaev 共2003兲 to use
those properties for fault tolerant quantum information
processing. We then describe methods for engineering
Majorana fermions in superconductor-topological insulator devices and prospects for their experimental observation.
1. Majorana fermions and topological quantum computing

As discussed in Sec. II.D.2, a well-separated pair of
Majorana bound states defines a degenerate two-level
system—a qubit. Importantly, the quantum information
in the qubit is stored nonlocally. The state cannot be
measured with a local measurement on one of the bound
states. This is crucial because the main difficulty with
Rev. Mod. Phys., Vol. 82, No. 4, October–December 2010

Measure (|012034>+|112134>)/ 2

1

2

3

4

1

2

3

4

t
Braid

Create

|012034>

FIG. 19. 共Color online兲 A simple operation in which two vortices are exchanged. The vortex pairs 12 and 34 are created in
the vacuum 共zero quasiparticle兲 state. When they are brought
back together they are in an entangled superposition of 0 and
1 quasiparticle states.

making a quantum computer is preventing the system
from accidentally measuring itself. The 2N Majorana
bound states define N qubits a quantum memory.
Adiabatically interchanging the vortices or more generally braiding them leads to the phenomenon of nonAbelian statistics 共Moore and Read, 1991兲. Such processes implement unitary operations on the state vector
兩␺a典 → Uab兩␺b典 that generalize the usual notion of Fermi
and Bose quantum statistics 共Nayak and Wilczek, 1996;
Ivanov, 2001兲. These operations are precisely what a
quantum computer is supposed to do. A quantum computation will consist of three steps, depicted in Fig. 19.
共i兲

Create: If a pair i , j of vortices is created, they will
be in the ground state 兩0ij典 with no extra quasiparticle excitations. Creating N pairs initializes the
system.

共ii兲

Braid: Adiabatically rearranging the vortices
modifies the state and performs a quantum computation.

共iii兲

Measure: Bringing vortices i and j back together
allows the quantum state associated with each
pair to be measured. 兩1ij典 and 兩0ij典 will be distinguished by the presence or absence of an extra
fermionic quasiparticle associated with the pair.

Though the quantum operations allowed by manipulating the Majorana states do not have sufficient structure to construct a universal quantum computer 共Freedman, Larsen, and Wang, 2002兲, the topological
protection of the quantum information makes the experimental observation of Majorana fermions and nonAbelian statistics a high priority in condensed-matter
physics 共Nayak et al., 2008兲. Current experimental efforts have focused on the ␯ = 5 / 2 quantum Hall state,
where interferometry experiments 共Das Sarma, Freedman, and Nayak, 2005; Stern and Halperin, 2006兲 can, in
principle, detect the non-Abelian statistics predicted for
the quasiparticles. Though recent experiments on the
quantum Hall effect have shown encouraging indirect
evidence for these states 共Dolev et al., 2008; Radu et al.,
2008; Willett, Pfeiffer, and West, 2009兲, definitive observation of the Majorana states has remained elusive. In
Sec. V.B.2 we describe the possibility of realizing these

3063

M. Z. Hasan and C. L. Kane: Colloquium: Topological insulators

states in topological insulator-superconductor structures.
The large energy scale associated with the energy gap in
Bi2Se3 may provide an advantage, so the required temperature scale will be limited only by the superconductor.

(a)

Φ =h/2e
S

M

Rev. Mod. Phys., Vol. 82, No. 4, October–December 2010

M

S

φ2

S φ
3

TI

e

Consider an interface between a topological insulator
and an s wave superconductor. Due to the superconducting proximity effect, Cooper pairs may tunnel from the
superconductor to the surface, leading to an induced superconducting energy gap in the surface states. The resulting 2D superconducting state is different from an ordinary superconductor because the surface states are not
spin degenerate and contain only half the degrees of
freedom of a normal metal. The superconducting state
resembles the spinless px + ipy topological superconductor discussed in Sec. II.D, which is also based on a
spin nondegenerate Fermi surface. Unlike the px + ipy
superconductor, the surface superconductor does not
violate T symmetry, and its Cooper pairs have even parity. The minus sign required by Fermi statistics is supplied by the ␲ Berry phase of the surface states. Like the
px + ipy superconductor, the surface superconductor will
have a zero energy Majorana state bound to a vortex
共Fu and Kane, 2008兲. Similar zero modes were later
found for superconducting graphene 共Ghaemi and Wilczek, 2007; Bergman and Le Hur, 2009兲, though those
modes were intrinsically doubled. Undoubled Majorana
bound states were found earlier by Jackiw and Rossi
共1981兲 in a related field theory model that had an extra
chiral symmetry. Interestingly, the Majorana states on a
topological insulator emerge as solutions to a 3D BdG
theory, so there is a sense in which their non-Abelian
statistics is inherently three dimensional 共Teo and Kane,
2010兲.
Majorana states can, in principle, be engineered and
manipulated using junctions of superconductors on the
surface of a topological insulator 共Fu and Kane, 2008兲. If
the phases on three superconductors that meet at a trijunction 关Fig. 20共b兲兴 are arranged such that 共␾1 , ␾2 , ␾3兲
= 共0 , 2␲ / 3 , 4␲ / 3兲, then a vortex is simulated, and a zero
mode will be bound to the junction. If the phases are
changed, the zero mode cannot disappear until the energy gap along one of the three linear junctions goes to
zero. This occurs when the phase difference across the
junction is ␲. At this point the Majorana bound state
moves to the other end of the linear junction. Combining these trijunctions into circuits connected by linear
junctions could then allow for the create-braid-measure
protocol discussed in Sec. V.B.1 to be implemented. The
state of two Majorana modes brought together on a linear junction can be probed by measuring the supercurrent across that junction.
There are many hurtles to overcome before this ambitious proposal can be realized. The first step is finding
a suitable superconductor that makes good contact with
a topological insulator. Probing the signatures of Majorana fermions and non-Abelian statistics will require

S

φ1

(c)

2. Majorana fermions on topological insulators

(b)

(d)
Φ =h/2e

S

S

M

S

h

QSHI

FIG. 20. 共Color online兲 Majorana fermions on topological insulators. 共a兲 A superconducting vortex or antidot with flux
h / 2e on a topological insulator is associated with a Majorana
zero mode. 共b兲 A superconducting trijunction on a topological
insulator. Majorana modes at the junction can be controlled by
adjusting the phases ␾1,2,3. 1D chiral Majorana modes exist at
a superconductor-magnet interface on a topological insulator.
共c兲 A 1D chiral Dirac mode on a magnetic domain wall that
splits into two chiral Majorana modes around a superconducting island. When ⌽ = h / 2e interference of the Majorana modes
converts an electron into a hole. 共d兲 Majorana modes at a
superconductor-magnet junction on a 2D QSHI.

ingenuity—what makes them good for quantum computing makes them hard to measure. A first step would
be to detect the Majorana state at a vortex, antidot, or
trijunction by tunneling into it from a normal metal. A
signature of the zero mode would be a zero-bias
anomaly, which would have a characteristic currentvoltage relation 共Bolech and Demler, 2007; Law, Lee,
and Ng, 2009兲.
Another venue for Majorana fermions on a topological insulator surface is a linear interface between superconducting and magnetically gapped regions 共Fu and
Kane, 2008; Tanaka, Yokoyama, and Nagaosa, 2009;
Linder et al., 2010兲. This leads to a 1D chiral Majorana
mode, analogous to the edge state of a 2D topological
superconductor 关Fig. 4共e兲兴. This can be used to construct
a novel interferometer for Majorana fermions 共Akhmerov, Nilsson, and Beenakker, 2009; Fu and Kane,
2009b兲. Figure 20共c兲 shows a superconducting island surrounded by magnetic regions with a magnetic domain
wall. The chiral Dirac fermions on the magnetic domain
wall incident from the left split into two chiral Majorana
fermions on opposite sides of the superconductor and
then recombine. If the superconductor encloses a flux
⌽ = h / 2e, then the Majorana fermions pick up a relative
minus sign analogous to the Aharonov-Bohm effect.
This has the effect of converting an incident electron
into an outgoing hole, with a Cooper pair of electrons
absorbed by the superconductor. This could be observed
in a three terminal transport setup.
Majorana bound states can also be engineered at the
edge of a 2D quantum spin Hall insulator utilizing magnetic and superconducting energy gaps 关Fig. 20共d兲兴 共Nilsson, Akhmerov, and Beenakker, 2008; Fu and Kane,
2009a兲. This and other geometries can, in principle, be
used to test the inherent nonlocality of Majorana fermion states 共Fu, 2010兲

3064

M. Z. Hasan and C. L. Kane: Colloquium: Topological insulators

VI. CONCLUSION AND OUTLOOK

Though the basic properties of topological insulators
have been established, the field is at an early stage in its
development. There is much work to be done to realize
the potential of these new and fascinating materials. In
this concluding section we discuss some recent developments and look toward the future.
In the history of condensed-matter physics, the single
most important ingredient in the emergence of a new
field is the perfection of the techniques for producing
high quality materials. For example, the intricate physics
of the fractional quantum Hall effect would never have
emerged without ultrahigh mobility GaAs. Topological
insulator materials need to be perfected so that they actually insulate. There has been substantial progress in
this direction. For instance, transport experiments on
Ca-doped crystals of Bi2Se3 show clear insulating behavior below around 100 K 共Checkelsky et al., 2009兲. However, the electrical resistance saturates at low temperature and the surface currents appear to be overwhelmed
by either bulk currents or currents in a layer near the
surface. This is a challenging problem because narrow
gap semiconductors are very sensitive to doping. Nonetheless, it seems clear that there is ample room for improvement. Thin films produced, for instance, by mechanical exfoliation 共as in graphene兲, or catalytically
generated Bi2Se3 ribbons and wires 共Peng et al., 2010兲
may be helpful in this regard. A particularly promising
new direction is the growth of epitaxial films of Bi2Se3
共Zhang et al., 2009, 2010兲 and Bi2Te3 共Li et al., 2009兲.
This has led to the recent observation of Landau quantization in the Dirac surface states 共Cheng et al., 2010;
Hanaguri et al., 2010兲. It will be interesting to observe
such quantization in a transport study. Present materials
pose a challenge due to competition between surface
and bulk states 共Checkelsky et al., 2009; Taskin and
Ando, 2009兲. The detailed study of the electronic and
spin transport properties of the surface states is called
for, complemented by a host of other probes, ranging
from optics to tunneling spectroscopy.
Another direction for future innovation will be the
study of heterostructures involving topological insulators
and other materials. In addition to providing a means
for protecting and controlling the population of the surface states, such structures could provide a step toward
the longer term goal of engineering exotic states, such as
Majorana fermions, with the surface states. There are
many material problems to be solved in order to find
appropriate magnetic and superconducting materials
which exhibit the appropriate proximity effects with the
surface states, and detailed experiments will be necessary to characterize those states. A recent development
along these lines is the discovery of superconductivity in
Cu-doped Bi2Se3 共Hor, Williams, et al., 2010兲. One can
imagine devices fabricated with techniques of modulation doping that have proved extremely powerful in
semiconductor physics. One can also imagine other devices that integrate magnetic materials with topological
Rev. Mod. Phys., Vol. 82, No. 4, October–December 2010

insulators to take advantage of the special spin properties of the surface states.
Topological insulating behavior is likely to arise in
other classes of materials in addition to the binary compounds Bi1−xSbx, Bi2Te3, Bi2Se3, and Sb2Te3. If one expands ones horizon to ternary compounds 共or beyond兲
the possibilities for exotic materials multiply. Candidate
materials will be narrow gap semiconductors which include heavy elements. One intriguing class of materials
is transition-metal oxides involving iridium. Shitade et al.
共2009兲 predicted that Na2IrO3 is a weak topological insulator. Pesin and Balents 共2010兲 suggested that certain
iridium based pyrochlore compounds may be strong topological insulators. Since these materials involve d electrons, a crucial issue will be to understand the interplay
between strong electron-electron interactions and the
spin-orbit interaction. Recent theoretical work predicts
topological insulator behavior in ternary Heusler compounds 共Chadov et al., 2010; Lin, Wray, Xia, Jia, et al.,
2010兲 and other materials 共Lin, Markiewicz, et al., 2010;
Lin, Wray, Xia, Xu, et al., 2010; Yan et al., 2010兲. These
are exciting new directions where further theoretical and
experimental work is called for.
Topological superconductors present another exciting
frontier direction. In addition to observing the surface
Majorana modes predicted for 3HeB 共Chung and Zhang,
2009兲, it will be interesting to predict and observe electronic topological superconductors, to characterize their
surface modes, and to explore their potential utility. To
this end there has been recent progress in developing
methods to theoretically identify topological superconductors based on their band structure 共Fu and Berg,
2010; Qi, Hughes, and Zhang, 2010兲.
More generally there may be other interesting correlated states related to topological insulators and superconductors. For example, Levin and Stern 共2009兲
showed that a T invariant fractional quantum spin Hall
state can be topologically stable. This points to a general
theoretical problem associated with the topological classification of interacting systems: How do we unify the
seemingly different notions of topological order epitomized by Thouless et al. 共1982兲 and by Wen 共1995兲? The
topological field theories studied by Qi, Hughes, and
Zhang 共2008兲, as well as connections with string theory
共Ryu and Takayanagi, 2010兲, provide steps in this direction, but a complete theory remains to be developed.
To conclude, recent advances in the physics of topological insulators have been driven by a rich interplay
between theoretical insight and experimental discoveries. There is reason for optimism that this field will continue to develop in exciting new directions.
ACKNOWLEDGMENTS

C.L.K. thanks L. Fu, E. J. Mele, and J. C. Y. Teo for
collaboration and NSF Grant No. DMR 0906175 for
support. M.Z.H. thanks L. A. Wray for assistance preparing figures, A. Bansil, R. J. Cava, J. G. Checkelsky, J.
H. Dil, A. V. Fedorov, Y. S. Hor, D. Hsieh, H. Lin, F.
Meier, N. P. Ong, J. Osterwalder, L. Patthey, D. Qian, P.

M. Z. Hasan and C. L. Kane: Colloquium: Topological insulators

Roushan, L. A. Wray, Y. Xia, and A. Yazdani for collaborations, and U.S. DOE 共Grants No. DE-FG-0205ER46200, No. AC03-76SF00098, and No. DE-FG0207ER46352兲, NSF 关Grant No. DMR-0819860 共materials兲
DMR-1006492兴, Alfred P. Sloan Foundation, and Princeton University for support.

REFERENCES
Agergaard, S., C. Sondergaard, H. Li, M. B. Nielsen, S. V.
Hoffmann, Z. Li, and Ph. Hofmann, 2001, New J. Phys. 3, 15.
Akhmerov, A. R., J. Nilsson, and C. W. J. Beenakker, 2009,
Phys. Rev. Lett. 102, 216404.
Alpichshev, Z., J. G. Analytis, J. H. Chu, I. R. Fisher, Y. L.
Chen, Z. X. Shen, A. Fang, and A. Kapitulnik, 2010, Phys.
Rev. Lett. 104, 016401.
Altland, A., and M. R. Zirnbauer, 1997, Phys. Rev. B 55, 1142.
Anderson, P. W., 1958, Phys. Rev. 109, 1492.
Ast, C. R., and H. Höchst, 2001, Phys. Rev. Lett. 87, 177602.
Avignone, F. T., S. R. Elliott, and J. Engel, 2008, Rev. Mod.
Phys. 80, 481.
Bergman, D. L., and K. Le Hur, 2009, Phys. Rev. B 79, 184520.
Bernevig, B. A., T. A. Hughes, and S. C. Zhang, 2006, Science
314, 1757.
Bernevig, B. A., and S. C. Zhang, 2006, Phys. Rev. Lett. 96,
106802.
Berry, M. V., 1984, Proc. R. Soc. London, Ser. A 392, 45.
Bloch, F., 1929, Z. Phys. 52, 555.
Boettger, J. C., and S. B. Trickey, 2007, Phys. Rev. B 75,
121402共R兲.
Bolech, C. J., and E. Demler, 2007, Phys. Rev. Lett. 98, 237002.
Büttiker, M., 1988, Phys. Rev. B 38, 9375.
Cade, N. A., 1985, J. Phys. C 18, 5135.
Caroli, C., P. G. de Gennes, and J. Matricon, 1964, Phys. Lett.
9, 307.
Castro Neto, A. H., F. Guinea, N. M. R. Peres, K. S. Novoselov, and A. K. Geim, 2009, Rev. Mod. Phys. 81, 109.
Chadov, S., X. L. Qi, J. Kübler, G. H. Fecher, C. Felser, and S.
C. Zhang, 2010, Nature Mater. 9, 541.
Chang, Y. C., J. N. Schulman, G. Bastard, Y. Guldner, and M.
Voos, 1985, Phys. Rev. B 31, 2557.
Checkelsky, J. G., Y. S. Hor, M. H. Liu, D. X. Qu, R. J. Cava,
and N. P. Ong, 2009, Phys. Rev. Lett. 103, 246601.
Chen, Y. L., J. G. Analytis, J. H. Chu, Z. K. Liu, S. K. Mo, X.
L. Qi, H. J. Zhang, D. H. Lu, X. Dai, Z. Fang, S. C. Zhang, I.
R. Fisher, Z. Hussain, and Z. X. Shen, 2009, Science 325, 178.
Cheng, P., C. Song, T. Zhang, Y. Zhang, Y. Wang, J. F. Jia, J.
Wang, Y. Wang, B. F. Zhu, X. Chen, X. Ma, K. He, L. Wang,
X. Dai, Z. Fang, X. C. Xie, X. L. Qi, C. X. Liu, S. C. Zhang,
and Q. K. Xue, 2010, Phys. Rev. Lett. 105, 076801.
Chung, S. B., and S. C. Zhang, 2009, Phys. Rev. Lett. 103,
235301.
Das Sarma, S., M. Freedman, and C. Nayak, 2005, Phys. Rev.
Lett. 94, 166802.
Das Sarma, S., C. Nayak, and S. Tewari, 2006, Phys. Rev. B 73,
220502共R兲.
de Gennes, P. G., 1966, Superconductivity of Metals and Alloys
共Benjamin, New York兲.
DiVincenzo, D. P., and E. J. Mele, 1984, Phys. Rev. B 29, 1685.
Dolev, M., M. Heiblum, V. Umansky, A. Stern, and D. Mahalu,
2008, Nature 共London兲 452, 829.
Dornhaus, R., and G. Nimtz, 1983, Narrow Gap SemiconducRev. Mod. Phys., Vol. 82, No. 4, October–December 2010

3065

tors, Springer Tracts in Modern Physics Vol. 98 共Springer,
Berlin兲.
Essin, A. M., J. E. Moore, and D. Vanderbilt, 2009, Phys. Rev.
Lett. 102, 146805.
Fradkin, E., E. Dagotto, and D. Boyanovsky, 1986, Phys. Rev.
Lett. 57, 2967.
Freedman, M. H., M. Larsen, and Z. Wang, 2002, Commun.
Math. Phys. 227, 605.
Fu, L., 2009, Phys. Rev. Lett. 103, 266801.
Fu, L., 2010, Phys. Rev. Lett. 104, 056402.
Fu, L., and E. Berg, 2010, Phys. Rev. Lett. 105, 097001.
Fu, L., and C. L. Kane, 2006, Phys. Rev. B 74, 195312.
Fu, L., and C. L. Kane, 2007, Phys. Rev. B 76, 045302.
Fu, L., and C. L. Kane, 2008, Phys. Rev. Lett. 100, 096407.
Fu, L., and C. L. Kane, 2009a, Phys. Rev. B 79, 161408共R兲.
Fu, L., and C. L. Kane, 2009b, Phys. Rev. Lett. 102, 216403.
Fu, L., C. L. Kane, and E. J. Mele, 2007, Phys. Rev. Lett. 98,
106803.
Fukui, T., T. Fujiwara, and Y. Hatsugai, 2008, J. Phys. Soc. Jpn.
77, 123705.
Fukui, T., and Y. Hatsugai, 2007, J. Phys. Soc. Jpn. 76, 053702.
Geim, A. V., and K. S. Novoselov, 2007, Nature Mater. 6, 183.
Ghaemi, P., and F. Wilczek, 2007, e-print arXiv:0709.2626.
Gmitra, M., S. Konschuh, C. Ertler, C. Ambrosch-Draxl, and J.
Fabian, 2009, Phys. Rev. B 80, 235431.
Greiter, M., X. G. Wen, and F. Wilczek, 1992, Nucl. Phys. B
374, 567.
Guo, H. M., and M. Franz, 2009, Phys. Rev. Lett. 103, 206805.
Gurarie, V., L. Radzihovsky, and A. V. Andreev, 2005, Phys.
Rev. Lett. 94, 230403.
Haldane, F. D. M., 1988, Phys. Rev. Lett. 61, 2015.
Halperin, B. I., 1982, Phys. Rev. B 25, 2185.
Hanaguri, T., K. Igarashi, M. Kawamura, H. Takagi, and T.
Sasagawa, 2010, Phys. Rev. B 82, 081305共R兲.
Hasan, M. Z., H. Lin, and A. Bansil, 2009, Phys. 2, 108.
Hirahara, T., T. Nagao, I. Matsuda, G. Bihlmayer, E. V.
Chulkov, Y. M. Koroteev, P. M. Echenique, M. Saito, and S.
Hasegawa, 2006, Phys. Rev. Lett. 97, 146803.
Hofmann, Ph., 2006, Prog. Surf. Sci. 81, 191.
Hor, Y. S., A. Richardella, P. Roushan, Y. Xia, J. G. Checkelsky, A. Yazdani, M. Z. Hasan, N. P. Ong, and R. J. Cava,
2009, Phys. Rev. B 79, 195208.
Hor, Y. S., P. Roushan, H. Beidenkopf, J. Seo, D. Qu, J. G.
Checkelsky, L. A. Wray, Y. Xia, S.-Y. Xu, D. Qian, M. Z.
Hasan, N. P. Ong, A. Yazdani, and R. J. Cava, 2010, Phys.
Rev. B 81, 195203.
Hor, Y. S., A. J. Williams, J. G. Checkelsky, P. Roushan, J. Seo,
Q. Xu, H. W. Zandbergen, A. Yazdani, N. P. Ong, and R. J.
Cava, 2010, Phys. Rev. Lett. 104, 057001.
Hsieh, D., D. Qian, L. Wray, Y. Xia, Y. S. Hor, R. J. Cava, and
M. Z. Hasan, 2008, Nature 共London兲 452, 970.
Hsieh, D., Y. Xia, D. Qian, L. Wray, J. H. Dil, F. Meier, J.
Osterwalder, L. Patthey, J. G. Checkelsky, N. P. Ong, A. V.
Fedorov, H. Lin, A. Bansil, D. Grauer, Y. S. Hor, R. J. Cava,
and M. Z. Hasan, 2009a, Nature 共London兲 460, 1101.
Hsieh, D., Y. Xia, D. Qian, L. Wray, F. Meier, J. H. Dil, J.
Osterwalder, L. Patthey, A. V. Fedorov, H. Lin, A. Bansil, D.
Grauer, Y. S. Hor, R. J. Cava, and M. Z. Hasan, 2009b, Phys.
Rev. Lett. 103, 146401.
Hsieh, D., Y. Xia, L. Wray, D. Qian, A. Pal, J. H. Dil, F. Meier,
J. Osterwalder, G. Bihlmayer, C. L. Kane, Y. S. Hor, R. J.
Cava, and M. Z. Hasan, 2009a, e-print arXiv:0909.5509.
Hsieh, D., Y. Xia, L. Wray, D. Qian, A. Pal, J. H. Dil, F. Meier,

3066

M. Z. Hasan and C. L. Kane: Colloquium: Topological insulators

J. Osterwalder, G. Bihlmayer, C. L. Kane, Y. S. Hor, R. J.
Cava, and M. Z. Hasan, 2010, e-print arXiv:1001.1574.
Hsieh, D., Y. Xia, L. Wray, D. Qian, A. Pal, J. H. Dil, J. Osterwalder, F. Meier, G. Bihlmayer, C. L. Kane, Y. S. Hor, R.
J. Cava, and M. Z. Hasan, 2009b, Science 323, 919.
Huertas-Hernando, D., F. Guinea, and A. Brataas, 2006, Phys.
Rev. B 74, 155426.
Ivanov, D. A., 2001, Phys. Rev. Lett. 86, 268.
Jackiw, R., 1984, Phys. Rev. D 29, 2375.
Jackiw, R., and C. Rebbi, 1976, Phys. Rev. D 13, 3398.
Jackiw, R., and P. Rossi, 1981, Nucl. Phys. B 190, 681.
Kane, C. L., and E. J. Mele, 2005a, Phys. Rev. Lett. 95, 226801.
Kane, C. L., and E. J. Mele, 2005b, Phys. Rev. Lett. 95, 146802.
Kaplan, D. B., 1992, Phys. Lett. B 288, 342.
Kitaev, A., 2000, e-print arXiv:cond-mat/0010440.
Kitaev, A., 2003, Ann. Phys. 303, 2.
Kitaev, A., 2009, AIP Conf. Proc. 1134, 22.
Kohmoto, M., B. I. Halperin, and Y. S. Wu, 1992, Phys. Rev. B
45, 13488.
König, M., H. Buhmann, L. W. Molenkamp, T. Hughes, C. X.
Liu, X. L. Qi, and S. C. Zhang, 2008, J. Phys. Soc. Jpn. 77,
031007.
König, M., S. Wiedmann, C. Brüne, A. Roth, H. Buhmann, L.
W. Molenkamp, X. L. Qi, and S. C. Zhang, 2007, Science 318,
766.
Laughlin, R. B., 1983, Phys. Rev. Lett. 50, 1395.
Law, K. T., P. A. Lee, and T. K. Ng, 2009, Phys. Rev. Lett. 103,
237001.
Lee, P. A., 2009, e-print arXiv:0907.2681.
Lee, P. A., and T. V. Ramakrishnan, 1985, Rev. Mod. Phys. 57,
287.
Lenoir, B., A. Dauscher, X. Devaux, R. Martin-Lopez, Y. I.
Ravich, H. Scherrer, and S. Scherrer, 1996, Proceedings of the
Fifteenth International Conference on Thermoelectrics 共IEEE,
New York兲 pp. 1–13.
Levin, M., and A. Stern, 2009, Phys. Rev. Lett. 103, 196803.
Li, Y. Y., G. Wang, X. G. Zhu, M. H. Liu, C. Ye, X. Chen, Y. Y.
Wang, K. He, L. L. Wang, X. C. Ma, H. J. Zhang, X. Dai, Z.
Fang, X. C. Xie, Y. Liu, X. L. Qi, J. F. Jia, S. C. Zhang, and Q.
K. Xue, 2009, e-print arXiv:0912.5054.
Lin, H., R. S. Markiewicz, L. A. Wray, L. Fu, M. Z. Hasan, and
A. Bansil, 2010, e-print arXiv:1003.2615.
Lin, H., L. A. Wray, Y. Xia, S. Jia, R. J. Cava, A. Bansil, and
M. Z. Hasan, 2010, Nature Mater. 9, 546.
Lin, H., L. A. Wray, Y. Xia, S. Y. Xu, S. Jia, R. J. Cava, A.
Bansil, and M. Z. Hasan, 2010, e-print arXiv:1004.0999.
Linder, J., Y. Tanaka, T. Yokoyama, A. Sudbo, and N. Nagaosa, 2010, Phys. Rev. Lett. 104, 067001.
Lin-Liu, Y. R., and L. J. Sham, 1985, Phys. Rev. B 32, 5561.
Liu, Y., and R. E. Allen, 1995, Phys. Rev. B 52, 1566.
Maciejko, J., C. Liu, Y. Oreg, X. L. Qi, C. Wu, and S. C.
Zhang, 2009, Phys. Rev. Lett. 102, 256803.
Majorana, E., 1937, Nuovo Cimento 14, 171.
Min, H., J. E. Hill, N. A. Sinitsyn, B. R. Sahu, L. Kleinman,
and A. H. MacDonald, 2006, Phys. Rev. B 74, 165310.
Moore, G., and N. Read, 1991, Nucl. Phys. B 360, 362.
Moore, J. E., 2009, Nat. Phys. 5, 378.
Moore, J. E., 2010, Nature 共London兲 464, 194.
Moore, J. E., and L. Balents, 2007, Phys. Rev. B 75, 121306共R兲.
Murakami, S., N. Nagaosa, and S. C. Zhang, 2004, Phys. Rev.
Lett. 93, 156804.
Nagato, Y., S. Higashitani, and K. Nagai, 2009, J. Phys. Soc.
Jpn. 78, 123603.
Rev. Mod. Phys., Vol. 82, No. 4, October–December 2010

Nakahara, M., 1990, Geometry, Topology and Physics 共Hilger,
Bristol兲.
Nayak, C., S. H. Simon, A. Stern, M. Freedman, and S. Das
Sarma, 2008, Rev. Mod. Phys. 80, 1083.
Nayak, C., and F. Wilczek, 1996, Nucl. Phys. B 479, 529.
Nielssen, H., and N. Ninomiya, 1983, Phys. Lett. 130B, 389.
Nilsson, J., A. R. Akhmerov, and C. W. J. Beenakker, 2008,
Phys. Rev. Lett. 101, 120403.
Nishide, A., A. A. Taskin, Y. Takeichi, T. Okuda, A. Kakizaki,
T. Hirahara, K. Nakatsuji, F. Komori, Y. Ando, and I. Matsuda, 2010, Phys. Rev. B 81, 041309共R兲.
Noh, H. J., H. Koh, S. J. Oh, J. H. Park, H. D. Kim, J. D.
Rameau, T. Valla, T. E. Kidd, P. D. Johnson, Y. Hu, and Q. Li,
2008, EPL 81, 57006.
Nomura, K., M. Koshino, and S. Ryu, 2007, Phys. Rev. Lett. 99,
146806.
Novoselov, K. S., A. K. Geim, S. V. Morozov, D. Jiang, M. I.
Katsnelson, I. V. Grigorieva, S. V. Dubonos, and A. A. Firsov,
2005, Nature 共London兲 438, 197.
Pankratov, O. A., 1987, Phys. Lett. A 121, 360.
Pankratov, O. A., S. V. Pakhomov, and B. A. Volkov, 1987,
Solid State Commun. 61, 93.
Park, S. R., W. S. Jung, C. Kim, D. J. Song, C. Kim, S. Kimura,
K. D. Lee, and N. Hur, 2010, Phys. Rev. B 81, 041405共R兲.
Patthey, F., W. D. Schneider, and H. Micklitz, 1994, Phys. Rev.
B 49, 11293.
Peng, H., K. Lai, D. Kong, S. Meister, Y. Chen, X. L. Qi, S. C.
Zhang, Z. X. Shen, and Y. Cui, 2010, Nature Mater. 9, 225.
Pesin, D. A., and L. Balents, 2010, Nat. Phys. 6, 376.
Prange, R. E., and S. M. Girvin, 1987, The Quantum Hall Effect 共Springer, New York兲.
Qi, X. L., T. L. Hughes, S. Raghu, and S. C. Zhang, 2009, Phys.
Rev. Lett. 102, 187001.
Qi, X. L., T. L. Hughes, and S. C. Zhang, 2008, Phys. Rev. B 78,
195424.
Qi, X. L., T. L. Hughes, and S. C. Zhang, 2010, Phys. Rev. B 81,
134508.
Qi, X. L., R. Li, J. Zang, and S. C. Zhang, 2009, Science 323,
1184.
Qi, X. L., Y. S. Wu, and S. C. Zhang, 2006, Phys. Rev. B 74,
085308.
Qi, X. L., and S. C. Zhang, 2010, Phys. Today 63 共1兲, 33.
Radu, P., J. B. Miller, C. M. Marcus, M. A. Kastner, L. N.
Pfeiffer, and K. W. West, 2008, Science 320, 899.
Ran, Y., Y. Zhang, and A. Vishwanath, 2009, Nat. Phys. 5, 298.
Read, N., and D. Green, 2000, Phys. Rev. B 61, 10267.
Roth, A., C. Brüne, H. Buhmann, L. W. Molenkamp, J. Maciejko, X. L. Qi, and S. C. Zhang, 2009, Science 325, 294.
Roushan, P., J. Seo, C. V. Parker, Y. S. Hor, D. Hsieh, D. Qian,
A. Richardella, M. Z. Hasan, R. J. Cava, and A. Yazdani,
2009, Nature 共London兲 460, 1106.
Roy, R., 2008, e-print arXiv:0803.2868.
Roy, R., 2009a, Phys. Rev. B 79, 195321.
Roy, R., 2009b, Phys. Rev. B 79, 195322.
Ryu, S., A. Schnyder, A. Furusaki, and A. W. W. Ludwig, 2010,
New J. Phys. 12, 065010.
Ryu, S., and T. Takayanagi, 2010, e-print arXiv:1001.0763.
Sato, M., and S. Fujimoto, 2009, Phys. Rev. B 79, 094504.
Sau, J. D., R. M. Lutchyn, S. Tewari, and S. Das Sarma, 2010,
Phys. Rev. Lett. 104, 040502.
Schnyder, A. P., S. Ryu, A. Furusaki, and A. W. W. Ludwig,
2008, Phys. Rev. B 78, 195125.
Schnyder, A. P., S. Ryu, A. Furusaki, and A. W. W. Ludwig,

M. Z. Hasan and C. L. Kane: Colloquium: Topological insulators

2009, AIP Conf. Proc. 1134, 10.
Semenoff, G. W., 1984, Phys. Rev. Lett. 53, 2449.
Seradjeh, B., J. E. Moore, and M. Franz, 2009, Phys. Rev. Lett.
103, 066402.
Sheng, D. N., Z. Y. Weng, L. Sheng, and F. D. M. Haldane,
2006, Phys. Rev. Lett. 97, 036808.
Shitade, A., H. Katsura, J. Kunes, X. L. Qi, S. C. Zhang, and
N. Nagaosa, 2009, Phys. Rev. Lett. 102, 256403.
Stern, A., and B. I. Halperin, 2006, Phys. Rev. Lett. 96, 016802.
Stern, A., F. von Oppen, and E. Mariani, 2004, Phys. Rev. B 70,
205338.
Su, W. P., J. R. Schrieffer, and A. J. Heeger, 1979, Phys. Rev.
Lett. 42, 1698.
Suzuura, H., and T. Ando, 2002, Phys. Rev. Lett. 89, 266603.
Tanaka, Y., T. Yokoyama, and N. Nagaosa, 2009, Phys. Rev.
Lett. 103, 107002.
Taskin, A. A., and Y. Ando, 2009, Phys. Rev. B 80, 085303.
Teo, J. C. Y., L. Fu, and C. L. Kane, 2008, Phys. Rev. B 78,
045426.
Teo, J. C. Y., and C. L. Kane, 2009, Phys. Rev. B 79, 235321.
Teo, J. C. Y., and C. L. Kane, 2010, Phys. Rev. Lett. 104,
046401.
Tewari, S., S. Das Sarma, C. Nayak, C. Zhang, and P. Zoller,
2007, Phys. Rev. Lett. 98, 010506.
Thouless, D. J., M. Kohmoto, M. P. Nightingale, and M. den
Nijs, 1982, Phys. Rev. Lett. 49, 405.
Tsui, D. C., H. L. Stormer, and A. C. Gossard, 1982, Phys. Rev.
Lett. 48, 1559.
Urazhdin, S., D. Bilc, S. D. Mahanti, S. H. Tessmer, T. Kyratsi,
and M. G. Kanatzidis, 2004, Phys. Rev. B 69, 085313.
Volkov, B. A., and O. A. Pankratov, 1985, Pis’ma Zh. Eksp.
Teor. Fiz. 42, 145 关JETP Lett. 42, 178 共1985兲兴.
Volovik, G. E., 1999, Pis’ma Zh. Eksp. Teor. Fiz. 70, 601 关JETP
Lett. 70, 609 共1999兲兴.
Volovik, G. E., 2003, The Universe in a Helium Droplet 共Clarendon, Oxford兲.
Volovik, G. E., 2009, JETP Lett. 90, 587.
Volovik, G. E., and V. M. Yakovenko, 1989, J. Phys.: Condens.
Matter 1, 5263.
von Klitzing, K., 2005, Philos. Trans. R. Soc. London, Ser. A
363, 2203.
von Klitzing, K., G. Dorda, and M. Pepper, 1980, Phys. Rev.
Lett. 45, 494.
Wang, Z., X. L. Qi, and S. C. Zhang, 2010, New J. Phys. 12,

Rev. Mod. Phys., Vol. 82, No. 4, October–December 2010

3067

065007.
Wen, X. G., 1995, Adv. Phys. 44, 405.
Wilczek, F., 1987, Phys. Rev. Lett. 58, 1799.
Wilczek, F., 2009, Nat. Phys. 5, 614.
Willett, R. L., L. N. Pfeiffer, and K. W. West, 2009, Proc. Natl.
Acad. Sci. U.S.A. 106, 8853.
Wolff, P. A., 1964, J. Phys. Chem. Solids 25, 1057.
Wray, L., S. Xu, J. Xiong, Y. Xia, D. Qian, H. Lin, A. Bansil, Y.
Hor, R. J. Cava, and M. Z. Hasan, 2009, e-print
arXiv:0912.3341.
Wray, L., S. Xu, J. Xiong, Y. Xia, D. Qian, H. Lin, A. Bansil, Y.
Hor, R. J. Cava, and M. Z. Hasan, 2010, Nat. Phys. 共to be
published兲.
Wu, C., B. A. Bernevig, and S. C. Zhang, 2006, Phys. Rev. Lett.
96, 106401.
Xia, Y., D. Qian, D. Hsieh, R. Shankar, H. Lin, A. Bansil, A.
V. Fedorov, D. Grauer, Y. S. Hor, R. J. Cava, and M. Z.
Hasan, 2009, e-print arXiv:0907.3089.
Xia, Y., D. Qian, D. Hsieh, L. Wray, A. Pal, H. Lin, A. Bansil,
D. Grauer, Y. S. Hor, R. J. Cava, and M. Z. Hasan, 2009, Nat.
Phys. 5, 398.
Xia, Y., L. Wray, D. Qian, D. Hsieh, A. Pal, H. Lin, A. Bansil,
D. Grauer, Y. S. Hor, R. J. Cava, and M. Z. Hasan, 2008,
e-print arXiv:0812.2078.
Xu, C., and J. E. Moore, 2006, Phys. Rev. B 73, 045322.
Yan, B., C. X. Liu, H. J. Zhang, C. Y. Yam, X. L. Qi, T. Frauenheim, and S. C. Zhang, 2010, Europhys. Lett. 90, 37002.
Yao, Y., F. Ye, X. L. Qi, S. C. Zhang, and Z. Fang, 2007, Phys.
Rev. B 75, 041401共R兲.
Zhang, G., et al., 2009, Appl. Phys. Lett. 95, 053114.
Zhang, H., C. X. Liu, X. L. Qi, X. Dai, Z. Fang, and S. C.
Zhang, 2009, Nat. Phys. 5, 438.
Zhang, S. C., and J. Hu, 2001, Science 294, 823.
Zhang, T., P. Cheng, X. Chen, J. F. Jia, X. Ma, K. He, L. Wang,
H. Zhang, X. Dai, Z. Fang, X. Xie, and Q. K. Xue, 2009,
Phys. Rev. Lett. 103, 266803.
Zhang, Y., K. He, C. Z. Chang, C. L. Song, L. Wang, X. Chen,
J. Jia, Z. Fang, X. Dai, W. Y. Shan, S. Q. Shen, Q. Niu, X. L.
Qi, S. C. Zhang, X. Ma, and Q. K. Xue, 2010, Nat. Phys. 6,
712.
Zhang, Y., Y. W. Tan, H. L. Stormer, and P. Kim, 2005, Nature
共London兲 438, 201.
Zheng, Y., and T. Ando, 2002, Phys. Rev. B 65, 245420.

