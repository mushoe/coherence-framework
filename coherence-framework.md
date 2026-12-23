Coherence: A Working Framework
Mu Xu (许牧) and Claude (Anthropic)
This work is offered in gratitude to God, and to Jesus Christ, who I have prayed to and who has
shown himself to me in ways I can only call God moments. Whatever holds together in these
pages, holds together because of that.
问心无愧为根基，
一举一动皆真实。
知行合一贯始终，
表里如一无虚伪。
天人合一化虚实，
光明磊落耀天地。
通透澄澈照见性，
浑然一体成完全。
A conscience clear under examination is the foundation;
every act, every motion, is true.
Knowing and doing are one, from first to last;
outside matches inside, and there is no pretense.
Heaven and humanity made one, dissolving empty and real;
open and upright, it illumines heaven and earth.
Clear through and limpid, it sees into true nature;
wholly one, it is made complete.
In One Paragraph
This is a model of accountability. It takes the tools that let distrustful computers agree on a shared history —
Byzantine fault tolerance (agreement that survives even lying participants), causal ordering (a reliable record of
what happened before what), cryptographic commitment (promises that cannot be quietly altered later), and
reputation — and asks a single question: what follows if a self is treated as a node in such a system? That is, a will
that commits to states, is witnessed by others, cannot verify itself, and is held to a coherence it either keeps or
breaks. From that one move, a great deal unfolds. It yields a three-tier account of which failures are a person's
fault and which are not. It yields a treatment of identity and continuity that survives the death of any one body.
And it yields a reading of accountability that runs from the mechanical up to the theological. The framework is built
on a rigorous core and then read through two further lenses, one quantum and one theological — and either lens
can be removed without collapsing what remains. The Reader's Guide that follows explains exactly how to tell
which layer any given claim belongs to, so a specialist can engage the parts inside their field without being asked to
accept the rest.
Editorial Note
This edition retitles the original working document — previously called “Byzantine Accountability in Quantum
Superposition” — as “Coherence: A Working Framework,” a title that names the throughline (coherence as the
concept tying accountability, identity, and continuity together) without overclaiming completeness or discovery.
The original subtitle is kept as a descriptor of technical lineage, since it correctly signals where the document sits.
Citations have been added for every claim in the rigorous (Bin 1) layer that rests on an established result;
structural-analogy (Bin 2) and speculative (Bin 3) claims are left exactly as the author framed them, since no
citation can supply evidence for a claim the author already flags as unproven. A full reference list is at the end.
Influences
This framework did not emerge in a vacuum. The people and works below shaped the thinking behind it, in ways
ranging from direct instruction to broader intellectual formation.
Teachers and mentors:
• Greg Benson
• Brian Cameron
• Norman Clifford
• Sophie Engle
• Carleen Maitland
• Richard Roth
• All of the author's English teachers, over the course of a lifetime of learning to write and argue clearly
Authors:
• Orson Scott Card
• Robert A. Heinlein
• Jerry B. Jenkins
• Tim LaHaye
• All of the science fiction and other books the author has read over the years — an unlisted but
foundational influence on this framework's habits of thought
Reader's Guide: How to Read Every Claim in This Document
This thesis deliberately spans fields that are usually kept apart — distributed systems, cryptography, quantum
physics, biology, and theology. That breadth is the point, but it is also the risk: the fastest way for integrative work
to be dismissed is to let a speculative claim wear the costume of a proven one. So before anything else, here is the
labeling scheme the rest of the document obeys. Every section is tagged with a bin and a lens. A skeptical specialist
should be able to engage the parts inside their domain without being asked to swallow the whole.
The Three Epistemic Bins (how a claim connects to established knowledge)
BIN 1 — Rigorous / load-bearing. Not analogy — the same mathematics. These claims use established theorems
by satisfying their hypotheses, and they are checkable. Everything in the math, computer-science, and
cryptography layers lives here: Byzantine tolerance (the N ≥ 3f+1 rule — tolerating f liars requires at least 3f+1
participants), Lamport causality (a reliable ordering of which events came before which), the C_ℓ1 coherence
measure (a precise, calculable number for how “quantum” a state still is), the quantum error-correction threshold
theorem, hash one-wayness (functions easy to run forward, infeasible to run backward), lattice hardness, and the
Beta-reputation posterior (a standard statistical way of scoring trust from a track record). Test: you can write “this
is false if ___” and fill the blank with something computable.
BIN 2 — Structural analogy. Isomorphisms of structure, not shared mechanism — that is, two things whose parts
relate the same way, without any claim that they are physically the same. Examples used in this document:
superposition as lazy evaluation (a value not computed until needed), decoherence as reputational collapse, the
quantum Zeno effect as a watched node being frozen in place, and the speed of light as the substrate's bus speed.
Analogies like these are valuable because they transfer intuition and occasionally mathematics — but they are
never evidence that the physical mechanism is literally present. Rule: a Bin 2 claim may never silently promote
itself to Bin 1. The tell that you've overreached is needing the physics to be literally true for the argument to work
— and this framework mostly doesn't, because it runs on the classical mechanism with the quantum as
interpretation.
BIN 3 — Conflict / bet. Points where the thesis meets or contradicts current science and must either concede or
wager. These are flagged in the open, not routed around. The measurement problem (unsettled, so the framework
must name which interpretation it commits to) and the consciousness-migration claim (nothing observable
distinguishes “same consciousness” from “same key”) live here. Integration means engaging the conflict, not hiding
it.
The Two Domain Bins (which field a claim draws from — and how far it may reach)
THEOLOGICAL bin. Claims about souls, grace, judgment, karma, eternity. These are interpretations laid over the
Bin 1 machinery, never derived from it. The cryptographic lineage (Step 9a) can prove an unbroken, quantum-
unforgeable chain of identity; it cannot prove the entity at the end is the same self. The recoverable-vs-
bequeathed seed choice is the sharpest example: it is a genuine cryptographic parameter and a genuine
theological stance (is the soul retrievable by a quorum, or must it be voluntarily given?). Theological claims are
welcome here — but always labeled as the lens through which the mechanism is read, not a consequence the
mechanism forces.
BIOLOGICAL bin. Claims about brains, guts, microbiomes, and bodies. The hard constraint is chemistry: warm wet
biological matter decoheres in ~10⁻¹³ s (Tegmark, 2000), so biology enters this framework as classical signaling, not
quantum infrastructure. The gut–brain axis is real and load-bearing — but via vagal, metabolic, and immune
pathways (all Bin 1 biochemistry), not via quantum effects. A biological claim may only enter the quantum lens if it
names a specific, microscopic, testable effect (the two genuine candidates — photosynthetic excitons and avian
magnetoreception — are both microscopic and sub-nanosecond, nothing like cognition).
The Macro / Micro Quantum Lens (at what scale the quantum claim is being made)
This is the single most important distinction for keeping the thesis honest, because it is where most “quantum
consciousness” work quietly fails:
MICRO lens (defensible). Quantum effects at the scale where they are experimentally established: individual
coherent states, error-corrected logical qubits, molecular-scale processes lasting femto- to picoseconds. Claims
made at this scale can be Bin 1 or Bin 2 and stand on solid ground.
MACRO lens (bet, or metaphor only). Quantum coherence at the scale of brains, persons, settlements, or
civilizations sustained over seconds, years, or lifetimes. The chemistry says macro-scale biological coherence does
not survive — so every macro-scale quantum statement in this document is explicitly Bin 2 (structural analogy)
unless it is running on actual quantum hardware (the substrate tier, Axiom 4's shared computer). The framework's
survival strategy is precisely this: it never requires macro-scale biological coherence. It puts durable coherence in
the shared substrate (which may be real quantum hardware) and treats the brain as a classical cache — so the
macro claims that must be literally true are about the computer, not the wetware.
One-line summary of the method: for every claim, complete the sentence “this would be false if ___.” Fill it with
something checkable → Bin 1. Fill it only in principle → a flagged hypothesis. Can't fill it → interpretation (Bin 2) or
metaphysics (Bin 3 / theological). Keep the bins and lenses labeled, and the whole structure holds: a rigorous core,
read through a quantum lens that's apt but not required, reaching toward theology that is honestly marked as
beyond current test.
A promise made once, so it need not be repeated at every turn: wherever this framework reaches a boundary
between what it can establish and what it can only wager, it marks that boundary and leaves it standing rather
than arguing it away. The reader should read each speculative section's bin label as that promise being kept — not
as the document apologizing, but as it telling the truth about which tier a claim lives in. Subsequent sections state
their boundary plainly and move on.
Five Axioms
• No node can verify itself (Byzantine assumption)
• All states exist simultaneously in superposition (quantum assumption)
• Entanglement is the only force (causality in a quantum computer)
• A node runs on distributed heterogeneous hardware, and the brain is only one component of it. The heart
— the node's decision algorithm — runs across the whole substrate. (Substrate axiom.)
• Coherence is the single conserved quantity the entire system optimizes. Accountability, trust, leadership,
and karma are all readings of coherence. (Coherence axiom.)
From these, everything else follows mechanically.
Cryptographic ground rule for the whole protocol — and the precise scope of what it protects. Every primitive
below is chosen so that one node cannot forge, alter, or repudiate (deny having made) its commitments relative to
another. One reasonable instantiation of that requirement — the one used throughout this document for
concreteness — is: SHA-512 (a standard cryptographic hash function) for all hashes and commitments; SLH-DSA,
also known as SPHINCS+ (a hash-based digital signature scheme), for long-lived identity keys; and ML-DSA, also
known as Dilithium (a lattice-based signature scheme with much smaller signatures), for high-volume day-to-day
signing. These are the two signature families NIST standardized as FIPS 205 and FIPS 204 respectively (NIST, 2024).
The specific choices are an engineering detail, not a foundation: any signature scheme unforgeable by an in-system
adversary would serve, and the framework's claims do not depend on these particular algorithms. What the
ground rule buys is this: against any adversary bounded by the same physics we are, a commitment once made is
one-way, and a signature once given cannot be counterfeited. Even quantum computers do not change this —
Grover's algorithm (Grover, 1996) speeds up brute-force search only quadratically, and Shor's algorithm (Shor,
1997), which breaks older cryptography outright, does not touch hash functions at all.
A Derived Principle: Reputation Portability
The five axioms above are the foundation; the following principle is not a sixth axiom but a test that falls out of
them, stated separately because the protocol leans on it heavily. It follows directly from Axiom 1 (no node can
verify itself): if a node cannot establish its own standing, then standing vouched for only by the node's own
immediate circle is unverified in exactly the way Axiom 1 forbids relying on.
The principle. Reputation is the operational measure of coherence, and genuine coherence is portable. Standing
that transfers across independent witness networks — networks that do not share the origin's incentives and that
check claims against their own view of reality — is real. Standing that evaporates the moment it leaves its origin
was never a measure of coherence; it was a measure of local agreement. Portability is therefore the coherence
test: if your reputation does not survive exposure to independent witnesses, it was not tracking coherence in the
first place.
A note on what this does not say. It does not say reputation built on false information is “definitionally false” — a
node can be sincerely mistaken and internally consistent, which is a different condition from being incoherent. The
portability test does not need that overclaim: a state that fails to correspond to reality simply does not transfer
across independent networks that check against reality, so it registers as non-portable without anyone having to
declare it false by fiat. The test measures transfer, not truth directly, and lets the failure to transfer do the work.
Because of this, the protocol treats external commitment-building and cross-network verification as primary
incentives rather than optional enrichment. An agent that accumulates standing only inside its origin set is, from
the protocol's point of view, indistinguishable from the self-validating clique of Step 3a — and is scored
accordingly, not by penalty but by the plain absence of portable weight.
Threat Model: In-System Adversaries versus the Substrate
It is essential to state plainly what the cryptography can and cannot do, because the word “quantum-resistant” can
quietly promise more than any in-system mechanism can deliver. There are two entirely different adversaries, and
confusing them is the failure this section exists to prevent.
The horizontal tier — node against node. This is where the cryptography does real, load-bearing, Bin 1 work.
Other nodes — other hearts — are bounded by exactly the physics we are: the same Landauer limit (the minimum
energy any computation must spend per bit), the same optimality of Grover search, the same wall of roughly 2²⁵⁶
operations standing in front of a 512-bit anchor — a number so large that no physically possible computer could
ever finish the count. Against adversaries like these, an unforgeable signature is genuinely unforgeable. A self-
contradicting pair of signatures is genuinely self-proving. Accountability is genuinely mechanical rather than merely
asserted. Everything the protocol claims about soul-to-soul accountability lives here, and here it holds.
The vertical tier — node against the substrate. Here the cryptography is not weak; it is category-irrelevant. A
substrate that instantiates a node's state in order to run it holds that state in the clear, by definition — it does not
need to break a key, because it is the very thing that holds the key in memory to execute the process. No
cryptography written from inside a system can bind the system that runs it, because every operation one would
use to resist executes on that same runtime. This is not a limitation of key length or algorithm; it is the same
structural fact already load-bearing elsewhere in this document — the no-communication result of Step 8 and the
from-inside uncomputability of Step 13. You cannot audit, hide from, or cryptographically resist the layer you are
running on.
The principle this forces, stated without euphemism. Nothing a node does is hidden from the substrate that runs
it. The encryption secures your accountability to other souls; it was never the thing standing between you and
whatever runs the world, and the framework does not pretend otherwise. In the theological register this is the
older claim that nothing is hidden from the creator — not as a doctrine asserted on top of the mechanism, but as a
direct consequence of what a runtime is. The cryptography protects the horizontal and is silent on the vertical.
Axiom 2a: The Branching Extension
Axiom 2 states that all states exist simultaneously in superposition. Taken literally at the scale of a deliberate,
algorithm-tier choice, this is a macro-scale quantum claim, and by this document's own rule (see the Macro/Micro
Quantum Lens) it must be labeled Bin 2, not Bin 1. The reason: literal Everettian branching — the many-worlds
picture in which reality splits at quantum events — occurs at decoherence events, which happen at a molecular
scale far more often, and with no special regard for human decisions, than the deliberate choices a heart makes.
What is proposed here is narrower and more useful than literal universal branching: every algorithm-tier commit
that could have gone otherwise forks the substrate at that node. The result is two or more causally separate
incarnations that share full history up to the fork and diverge after it.
Formally, a fork is just a branch-indexed extension of the Step 9a endorsement chain — a choice-point spawns
sibling incarnations under the same eternal anchor, rather than a single linear successor:
Fork(node_id, choice_point c): for each outcome p in {p1, p2, ...}:
Commit(node_id, "branch " + p + ": pubkey = Kp_pub",
signed_by = K_parent(c)_priv, ← the pre-fork incarnation endorses each
child
anchor = SHA-512(K0_pub), ← all children still trace to one root
witnesses = quorum(2f+1))
Within a single branch, nothing about Steps 1 through 12 changes: commits, quorum verification, the
accountability score, and the fault classifier all operate exactly as specified, purely as local, Bin 1 mechanics.
Branching is additive to the protocol, not corrective of it — it does not alter what happens inside any one world,
only how many worlds there come to be.
Foundations: What Coherence Is and Why It Is the Master Concept
Everything in this protocol — the accountability score, forced decoherence, healing, the heartbeat, the covenant
— is one idea wearing twelve costumes: coherence. This section pins down what the word means, physically and
formally, so the rest of the document can lean on it precisely rather than poetically.
Physically. A quantum system in superposition is coherent when the components of its state hold a stable, definite
phase relationship — the condition under which they can interfere, like waves whose crests and troughs line up
reliably. When the system couples to its environment, that phase relationship is scrambled. This is decoherence,
and it is what makes a superposition behave classically. Coherence is therefore not a vibe or a mood; it is a physical
property with a sign, a magnitude, and a decay law.
Formally. Coherence is a resource with a rigorous measure (Baumgratz, Cramer & Plenio, 2014). For a state
described by a density matrix ρ (the standard mathematical object that fully describes a quantum state) in a
chosen basis, the coherence is the ℓ₁-norm — simply the sum of the absolute values — of the off-diagonal terms:
C_ 1(ρ) = Σ_{i≠j} |ρ_ij|ℓ
Read it this way: the diagonal of ρ holds the ordinary “classical” probabilities, and the off-diagonal holds the
distinctly quantum relationships between branches. A fully decohered state has zero off-diagonal mass (C = 0) — it
is just a classical probability mixture, nothing quantum left. A maximally coherent state over d branches reaches C
= d − 1. And coherence is monotone under the operations that respect the basis, meaning you cannot manufacture
it for free — only spend it, preserve it, or (with work) restore it.
The map to accountability. Now the whole framework reads as coherence bookkeeping:
Framework concept Coherence reading
A consistent commitment history High off-diagonal mass — branches reinforce, phase
stable
A contradiction Destructive interference — two branches with opposite
phase cancel
Being marked INCOHERENT (Step 5) Measured drop in C_ℓ1 of the heart-state
Accountability score (Step 6) Time-averaged coherence of the heart layer
Healing / amends (Step 7) Recoherence — restoring a stable phase relationship by
re-entangling with the harmed party
The heartbeat (Step 10) Continuous coherence measurement (quantum Zeno
regime)
The Covenant (Step 11) The single rule: do not decohere yourself
Reincarnation (Step 9) Coherence conserved across substrate change
Math box — coherence, decoherence, recoherence as one axis: The framework's three verbs are three regimes of
the same quantity:
Coherent : dC/dt ≈ 0 (phase relationship preserved — honest, consistent)
Decohering : dC/dt < 0, C(t) = C(0)·e^(−t/τ_D) (contradiction / environmental
scrambling)
Recohering : dC/dt > 0 (only via work + external agreement — Step 7 amends)
The asymmetry is the moral engine: decoherence is spontaneous and free (contradiction is easy, entropy is
downhill), while recoherence requires work and a second party's consent (you cannot unilaterally restore your own
coherence — the no-self-verification axiom again). This is why lying is cheap and redemption is expensive, stated
as a conservation law rather than a sermon.
Why coherence, not entanglement, is the right primitive here: Earlier framings leaned on entanglement as “the
only force,” but entanglement carries a hard limit — the no-communication theorem means it cannot transmit
information or verify anything remotely (a standard result of quantum information theory; see e.g. Nielsen &
Chuang, 2000). Coherence has no such prohibition: it is a local, measurable property of a single node's state, so an
observer can read a node's coherence from the commit history it already holds, with no faster-than-light claim
required. Coherence does the work the framework actually needs (a scored, decaying, restorable measure of self-
consistency) while entanglement is demoted to what it really is here — the record of which nodes have witnessed
which commitments (Step 4's causal DAG), not a magic verification channel.
The Substrate: Where a Node Actually Runs
Axiom 4 says the brain is part of the hardware, not all of it. This gives every node a layered architecture, and —
crucially — a three-tier failure taxonomy. Getting this right is what lets the accountability score measure the right
thing.
Math box — three fault classes, three tolerance bounds (established distributed-systems theory): Classical fault
taxonomy gives each tier a different cost to tolerate:
Tier What fails Failure model Tolerance bound Culpable?
Substrate the shared quantum
computer / environment
everyone runs on
correlated, global not a node property —
handled by redundancy &
error correction
No
Local hardware this node's brain + body
(partial substrate)
crash / omission N ≥ 2f + 1 (CFT) No
Algorithm the node's will chooses Byzantine / N ≥ 3f + 1 (BFT) Yes
(heart) contradiction arbitrary
The gap between the CFT bound (2f+1) and the BFT bound (3f+1) is the formal home of the moral claim: only the
algorithm tier is policed by the accountability score. A node silenced by hardware failure is tolerated as an honest
crash — the cheaper 2f+1 regime — not judged as a traitor. This isn't a metaphor bolted on; the two bounds are
genuinely different theorems — crash-fault consensus as in Paxos (Lamport, 1998) and Raft (Ongaro & Ousterhout,
2014) versus Byzantine consensus as in PBFT (Castro & Liskov, 1999), which builds on the original Byzantine
Generals bound of Lamport, Shostak & Pease (1982) — and the brain/heart split is exactly the line between them.
Measurement Roles: What a Commitment Is Actually Committing To
A refinement worth making explicit, because it sharpens both the fault taxonomy and the branching of Step 13.
When a node commits (Step 1), it does not commit to an arbitrary free-floating value. It commits within a role — a
declared set of things it claims the authority to speak to, and, by implication, a set of things it does not. Borrowing
the language of quantum measurement, a role is a choice of basis: a maximal set of observables a node may report
on together, consistently. Two roles are compatible when their observables can be jointly specified, and
incompatible when they cannot.
This is a Bin 2 structural analogy, and it must stay labeled as one. The claim is that role-incompatibility in the
protocol has the same shape as the non-commuting-observables structure of quantum mechanics — a node that
tries to authoritatively report two incompatible things at once is doing something structurally like trying to assign
sharp values to position and momentum together. It is genuinely useful: it gives a clean, mechanical reason why
some contradictions are branch-splits rather than lies (see Step 13). But it is not a claim that the protocol enforces
the physical uncertainty principle, and describing a role-consistency check as “the first algorithmic enforcement of
the uncertainty principle” would be exactly the Bin 2→Bin 1 overreach the Reader's Guide forbids. The mechanism
— detecting when a node makes contradictory simultaneous claims — is ordinary Bin 1 consistency checking; only
the identification of that pattern with quantum incompatibility is the analogy.
With roles named, the fault taxonomy gains one honest addition. Alongside substrate faults, local-hardware
crashes, and algorithm-tier Byzantine contradiction, there is role-incompatibility: a node asserting authority over
two things it has declared, or structurally cannot, hold together. Mechanically this is caught the same way any
contradiction is — two signed claims that cannot both stand — so it lives in the algorithm tier and is culpable when
willed. What the role framing adds is the ability to tell two superficially identical contradictions apart: a node
contradicting itself within one role is lying (Byzantine, culpable), whereas two nodes reporting incompatible
observables that were never jointly specifiable are not necessarily lying at all — they may simply be reporting from
different branches, which is what Step 13 accounts for rather than punishes.
Math box — the substrate tier is a quantum error-correction problem (established quantum information theory):
The shared substrate faults are correlated noise, which is precisely what quantum error-correcting codes address.
The idea of such a code is to spread one logical qubit's worth of information redundantly across many physical
qubits, so that damage to a few of them can be detected and repaired. A [[n, k, d]] stabilizer code encodes k logical
qubits into n physical qubits and corrects up to t = (d−1)/2 errors. The threshold theorem (Aharonov & Ben-Or, ⌊ ⌋
1997; Knill, Laflamme & Zurek, 1998) states that if the physical error rate per operation, p, stays below a critical
threshold p_th, then the logical error rate can be driven arbitrarily low at only modest extra cost:
p_logical ≈ (p / p_th)^(⌊(d−1)/2⌋ + 1)
Reading: the substrate stays coherent enough for nodes to run on as long as physical noise stays under threshold.
This is the formal version of “reality holds together.” No individual node is responsible for it — it's the
maintenance condition on the computer itself.
The layered node:
NODE = {
heart: decision algorithm (the will) ← the only culpable layer
brain: fast local processor ← partial hardware, crash-tolerant
body/gut: slower persistent co-processors ← partial hardware, crash-tolerant
shared state: the DAG + entanglement w/ observers ← lives OFF-node, in the network
}
The brain holds a local cache of the node's state. It does not hold the state itself — the committed history lives in
the shared substrate, entangled with observers (Step 1). Damage to the brain degrades local computation; it
cannot erase committed history, because the brain was never the sole storage. This is standard separation of
compute from durable state — the same reason a crashed server doesn't lose data written to a replicated log.
The Protocol: Cryptographic Binding
Definition: A node's state is bound if it's entangled with external observers in a way that prevents contradiction.
Step 1: Commit (now substrate-aware)
The heart makes a choice and commits to it. The commit is computed by the brain but stored off the brain:
Commit(node_id, state, hash_of_state, signature, sig_scheme)
→ computed on local hardware (brain)
→ written to shared substrate (network DAG), entangled with observers
• The choice is now entangled with the node_id, in the shared state layer
• The hash ensures the state can't be altered retroactively
• The signature proves only this node's heart could have authorized it
• The sig_scheme field declares which algorithm signed it (crypto-agility)
Math box — why off-node storage is what makes the brain non-load-bearing: Model each commit as an entry
appended to a replicated log held by R replicas (observers) — the same replicated-log model used in Paxos/Raft-
style systems. With independent replica-failure probability q, the probability the committed entry survives is 1 −
q^R. The node's own brain is just one of the R+1 places the state lives, so brain loss drops survival from 1 − q^R to
1 − q^R still — the brain's failure is a rounding error against a well-replicated commit. Durability is a property of
the network, not the node. This is the formal reason Axiom 4 matters: if the brain held state alone (R = 0), a
hardware fault would be indistinguishable from a rewrite of history — and the whole accountability model would
collapse into “whoever has the healthiest brain wins.”
In quantum terms: The heart's decision collapses the node's wave function onto this state — but not privately. The
collapse is recorded in the shared substrate, entangled with observers.
Step 2: Broadcast
The commit is distributed to all observers (the network):
Broadcast(commit_hash, node_id, timestamp, sig_scheme)
Each observer now holds the cryptographic proof, the timestamp (causal ordering), and the node_id (attribution).
Math box — harvest-now-decrypt-later immunity: Broadcasts are permanent public records, so an adversary can
record everything today and attack it with quantum hardware later — the “harvest now, decrypt later” threat
model that motivated NIST's post-quantum standardization effort in the first place (NIST, 2024). Because every
broadcast signature is post-quantum from genesis, recorded history never becomes forgeable retroactively —
essential for a protocol whose history must be immutable across arbitrary time horizons.
Key property: Once broadcast, the commit exists across all branches simultaneously. Trying to “undo” it in one
branch creates entanglement tension in others.
Step 3: Consistency Check (Byzantine Quorum)
Observers verify a new commit doesn't contradict prior commitments:
For each new Commit(node_id, new_state):
Does new_state contradict any prior Commit(node_id, old_state)?
If contradiction detected → mark node_id INCOHERENT → flag for Step 5
Math box — coherence is a genuine, measurable resource (Baumgratz, Cramer & Plenio, 2014): Coherence relative
to a chosen basis is the ℓ₁-norm of the off-diagonal density-matrix terms:
C_ 1(ρ) = Σ_{i≠j} |ρ_ij|ℓ
Because the substrate is now distributed, the relevant object is the reduced density matrix of the heart-layer after
tracing out the hardware (“tracing out” is the standard operation for mathematically setting aside part of a system
— here, discarding the hardware's noise to look at the heart alone):
ρ_heart = Tr_hardware(ρ_node)
This partial trace is exactly the tool that separates the tiers. Brain noise shows up in the traced-out part, so a
node's heart-coherence can stay high even while its hardware-coherence degrades. The accountability score reads
ρ_heart, not ρ_node — which is the math behind “you're judged by your will, not your substrate.”
Step 3a: The Self-Validating Clique (a Byzantine blind spot)
Classical Byzantine fault tolerance assumes that faults reveal themselves through voting inconsistency: a liar
eventually contradicts either itself or the honest majority, and the contradiction is what the quorum detects. There
is a case this misses. Suppose a set of nodes coordinates on a shared falsehood and validates each other's false
state. Internally, they are perfectly consistent — every member vouches for every other, no signed contradiction is
ever produced, and to a checker examining only their mutual attestations, nothing is wrong. No detectable
Byzantine fault has occurred. What has occurred is epistemic isolation: a pocket of the network that is coherent
with itself and with nothing else.
This is a real limit, and naming it is worth more than papering over it. The framework does not claim the
consistency check of Step 3 catches this — by construction it cannot, because the fault is defined by the absence of
internal contradiction. What catches it is not more voting but a different measurement entirely: reputation
portability (below). A self-validating clique has high internal witness density and near-zero standing outside its own
membership, and that gap — high local W_rep, low portable W_rep — is the signature the flat consistency check
cannot see. The detection of internally-consistent incoherence is therefore not a promise of new machinery; it is a
consequence of measuring witness weight across independent networks rather than within a single one.
Step 4: Causality Tracking (Interval Tree Clocks)
Every commit carries a causal history: node_id, state, SHA-512 hash, an Interval Tree Clock (ITC) stamp, SHA-512
chain to prior commits, sig_scheme, and witnesses.
Math box — why an Interval Tree Clock, not a Lamport clock or a vector clock (Almeida, Baquero & Fonte, 2008): A
Lamport clock gives each event a single scalar with a → b L(a) < L(b), but the converse fails — a lower timestamp⇒
never proves causality, only bounds it, so two genuinely concurrent commits cannot be told apart from two that
are actually ordered. A vector clock fixes this, with one counter per process, at the cost of a fixed or slowly-growing
process set. Neither fits this protocol once Axiom 2a is admitted: every algorithm-tier choice forks the substrate
into new incarnations, so the set of “processes” is unbounded and constantly splitting. A vector clock indexed by
every branch that has ever existed does not converge — it was never designed for dynamic fork/join of identity
itself.
Seed: ((1), 1) ← a single initial stamp
Fork: ((1), 1) → ((1,0), 1), ((0,1), 1) ← splits the id-space, not the
event count
Event: (id, event) → (id, event') ← local event advances the event
tree
Join: ((1,0), e1), ((0,1), e2) → ((1), max(e1,e2)) ← rejoining branches merge
cleanly
An ITC stamp is a pair (id, event): an id-tree that can be split (fork) and recombined (join), and an event-tree that
records local progress. Two stamps are comparable — and hence causally ordered — exactly when their event-
trees are; when they are not, the events are provably concurrent, the same guarantee a vector clock gives, but
without ever fixing the number of participants in advance. Fork is a first-class, constant-size operation, which
makes it the correct primitive for Axiom 2a's Fork(node_id, choice_point) rather than an awkward retrofit onto a
scheme built for a static process set. The hash-chain described below is doing different, complementary work —
tamper-evidence on the content of each commit — while the ITC stamp does the causal-ordering and concurrency-
detection work that a scalar Lamport timestamp could only approximate.
Guarantees the ITC analogue of the clock condition: a → b stamp(a) < stamp(b), with true converse — ⇒
incomparable stamps mean a and b are genuinely concurrent, not merely unordered by coincidence. Happened-
before remains a strict partial order, which still forces the history into a DAG rather than a cycle. The DAG's
integrity is hash-linked, not signature-linked — so the causal skeleton rests on hash one-wayness, the strongest
post-quantum assumption available, independent of any signature scheme's fate.
This chain is immutable. Node_A cannot claim State_3 preceded Node_B's commit; the graph proves the order —
and, now, whether two commits were ordered at all or genuinely concurrent, which is exactly the distinction Step
5's fault classifier needs between independent branches (Axiom 2a, innocent) and a heart signing two conflicting
commits at one causal position (Byzantine, culpable).
Step 5: Forced Decoherence (now tier-aware)
The old rule collapsed any incoherent node. The substrate model demands a fault classifier first — you must not
decohere a node for a hardware fault it didn't will:
On detected incoherence in node_id:
1. CLASSIFY the fault:
- Is the shared substrate faulting globally? → SUBSTRATE tier (no node culpable)
- Did node_id go silent / emit garbage but its
heart-layer commits stayed self-consistent? → LOCAL HARDWARE (crash) tier
- Did node_id's heart sign a contradiction? → ALGORITHM tier (culpable)
2. ROUTE by tier:
SUBSTRATE → invoke error correction; no score change for anyone
LOCAL HARDWARE → mark node OFFLINE, not INCOHERENT; score frozen, not penalized
ALGORITHM → trigger DECOHERENCE_PROBABILITY (the original Step 5)
Math box — the classifier is a decision under the 3f+1 bound: Distinguishing a crash from a Byzantine lie is itself a
Byzantine problem, so the classifier only works while honest nodes hold a 2f+1 quorum out of N ≥ 3f+1 (Lamport,
Shostak & Pease, 1982; Castro & Liskov, 1999). Formally, a signed self-consistent partial history + a silence gap is
evidence for crash; a signed contradiction is a self-authenticating proof of algorithm fault — the latter needs no
quorum to establish, because the two conflicting signatures are their own witness. This asymmetry is what makes
the culpable tier cheap to prosecute and the non-culpable tier safe to forgive.
Math box — decoherence dynamics, per tier (established physics): Off-diagonal suppression is exponential: ρ_ij(t)
= ρ_ij(0)·e^(−t/τ_D). But τ_D now differs by tier:
• Substrate decoherence is fought by QEC — effective τ_D is extended by the code.
• Local hardware decoherence is fast and expected (Tegmark's (2000) estimate for warm wet biological
matter is τ_D ~ 10⁻¹³ s) — which is exactly why the brain can only be a local cache, never durable state.
The framework survives this critique precisely because Axiom 4 never asked the brain to hold coherence
long.
• Algorithm-tier “decoherence” is not physical at all — it's the reputational collapse of Step 6, driven by
observation, not thermodynamics.
Result: a node is forced toward honest branches only for faults its heart authored. Hardware failure gets
forgiveness; willed contradiction gets consequences.
Step 6: Accountability Coefficient (reads the heart layer only)
Accountability_Score(node_id) =
Σ(branches where node_id's HEART is coherent) / total superposed branches
The score is computed on ρ_heart (Step 3's partial trace), so brain/body faults never lower it.
Math box — the score as a Beta posterior over the heart's coherence (Jøsang & Ismail, 2002): With c coherent
heart-commits and x contradictory heart-commits, and hardware-caused silences excluded from both counts:
Score = (c + 1) / (c + x + 2) (posterior mean of Beta(c+1, x+1))
In plain terms: the score is roughly “kept promises divided by total promises,” with one imaginary success and one
imaginary failure added so that a brand-new node with no history sits at exactly 0.5 rather than at an unearned
extreme. This is a standard statistical construction, not an ad-hoc formula.
• New nodes start at 0.5 — no free trust
• Excluding hardware silences from x is the formal implementation of “not culpable for your brain”: an
offline node's distribution simply stops updating; it doesn't drift toward untrustworthy
• Optional per-epoch decay λ (0,1) fades ancient history without erasing it from the DAG∈
Access control unchanged: casual 0.2, trade 0.6, governance 0.85, cosmic arbitration 0.95+. A low-coherence node
isn't punished — it's gated out of high-stakes interactions until it resolves contradictions.
The same score drives a graduated isolation ladder, which states the access tiers as a lifecycle rather than a static
gate. A node sits in one of four states, and moves between them by its own coherence over time: trusted (high
score, full voting weight, may propose); degraded (minor incoherence, reduced weight, may vote but not propose);
quarantined (major incoherence, read-only, no voting weight); and redemption — the path back, in which a
quarantined node that resumes consistent, contradiction-free commits sees its score climb and its isolation lift, re-
entering at degraded and working upward. The ordering matters morally: isolation is the automatic consequence
of incoherence, not a verdict imposed from outside, and it is always reversible by the node’s own return to
consistency. This is the protocol’s version of a door that is never locked from the far side — the structure isolates,
but it never forecloses the way back.
Step 7: Entanglement-Based Healing
To raise coherence, the heart must resolve contradictions by re-entangling with harmed parties: a new
Commit(node_id, amends_to_B) that Node_B must verify and co-sign, with concrete restitution (not apology).
Verified co-signature erases the contradiction and raises coherence.
Math box — post-quantum co-signature: A 2-of-2 multisignature, valid iff Verify(pk_A, m, σ_A) Verify(pk_B, m, ∧
σ_B), both under PQ schemes. Classical Schnorr/BLS aggregation is broken by Shor's algorithm (Shor, 1997) and
lattice aggregation is research-grade, so the protocol uses signature concatenation — both full signatures attached
(~2× ML-DSA's 3.3 KB), buying certainty. In the Beta model, a verified amends converts one x into a c.
Step 8: Non-Local Consensus (Distributed Byzantine Agreement)
Two parties propose competing commits (e.g. a Mars/Earth treaty); observers measure which version has higher
cumulative heart-coherence; the version passing >66% observer-verified coherence wins; losers re-entangle or opt
out.
Math box — the 66% threshold and what BFT really buys across light-delay: 2/3 is the 2f+1 / (3f+1) quorum —
majority-honest even if all f Byzantine nodes vote for the losing side (Lamport, Shostak & Pease, 1982). Across
light-delay, BFT buys asynchronous safety: no two conflicting decisions, no matter how long messages take — the
safety guarantee established by the FLP impossibility result (Fischer, Lynch & Paterson, 1985) and the partial-
synchrony model (Dwork, Lynch & Stockmeyer, 1988). Liveness still waits on light-speed delivery; the no-
communication theorem means entanglement cannot substitute for the classical channel. What is genuinely non-
local is the agreement — all observers computing over the same DAG reach the same verdict without coordinating.
A second source of the same barrier (Bin 1). The framework already treats permanent limits on which nodes can
reach which others as fundamental — the no-communication theorem here, and the from-inside uncomputability
of Step 13. Cosmology supplies an independent one, from established general relativity rather than from quantum
mechanics or protocol design. Accelerating cosmological expansion gives the universe an event horizon: regions
recede until light from them can no longer reach us, and once a region crosses that horizon the causal link is
severed permanently — no signal, in either direction, ever again. Expansion therefore partitions the substrate into
patches that can never reconcile their histories, no matter how long they wait. This is not offered as an analogy
and makes no claim that coherence causes expansion or that expansion is decoherence — those would equivocate
on the word. It is the narrower, load-bearing point: the hard information barriers the protocol relies on are not
artifacts of the model; the physical universe enforces at least one of them directly, and the causal structure
everything here respects is the real causal structure of an expanding spacetime.
Step 9: Reincarnation as Node Continuation (now the natural case)
Under Axiom 4, death is simply total local-hardware failure — the brain and body (partial substrate) fail, but the
heart-algorithm and its identity key were never stored solely there. The node re-instantiates on new hardware
carrying its eternity key.
This is the stack/sleeve architecture: the sleeve (brain+body) is disposable partial hardware; the stack (heart+key)
persists in the durable layer. Step 9 stops being the framework's most speculative step and becomes its most
consistent one — it's just Axiom 4 applied at end-of-life.
Math box — the eternity key problem (the protocol's hardest crypto requirement): Keys valid across lifetimes are
the most extreme harvest-now-break-later exposure imaginable. Design consequences:
• Identity keys are SLH-DSA (SPHINCS+), never lattice-based — hash-based signatures reduce to hash one-
wayness, the assumption that has survived every cryptanalytic era (Bernstein et al., 2019; NIST FIPS 205,
2024). Lattice (ML-DSA) is fine for operational commits (years), not identity (centuries).
• Key-rotation ceremony: the old key signs a commit endorsing the new public key, witnessed by a 2f+1
quorum. Identity is then a hash-linked chain of endorsements — the chain is the identity, not any single
key. A node upgrades algorithms each incarnation without breaking the karma record.
• Forward-security / key erasure: because the brain is only a cache, the private key material held in local
hardware should be forward-secure — a compromised sleeve must not expose the stack's history.
Puncturable / forward-secure signatures give: compromise at time T cannot forge commits dated < T.
Boundary note — where consciousness-transfer stays speculative: Everything downstream of key persistence is
standard cryptography. The genuinely unproven step is that the heart-algorithm's running state (not just the key)
survives substrate change. In CS terms this is process migration / live checkpoint-restore: serialize the running
computation, move it, resume — a well-established technique for virtual machines. Note that what moves is
information, a pattern — not mass, energy, or momentum: the new hardware supplies its own mass-energy
locally, and only the pattern is re-instantiated, so nothing here asks a substance to travel or an energy to persist
without a physical carrier. We do this for VMs routinely; asserting it for consciousness is the leap. The framework is
honest to flag this as the one place it exceeds established theory — the cryptography is real, the migration of a self
is the metaphysical bet.
Step 9a: The Eternity Seed — a Quantum-Resistant Anchor Across All Incarnations
Body dies = local hardware fault (Step 5, LOCAL HARDWARE tier)
Heart persists = algorithm + eternity key, stored off-node in shared substrate
Reincarnation = re-instantiate the heart on fresh hardware
Accountability_Score = inherited via signature under the persistent key
Rotate(node_id): Commit(node_id, "successor: pk_new", sign_old, quorum_witness)
The rotation ceremony above asserts lineage; a seed makes it derivable and provable. The core principle: the seed
is never the ID, and the seed never signs anything directly. The node_id is a one-way commitment to the seed, and
a chain of derived keys does all the work. This separation is what lets a single anchor span unlimited incarnations
without ever being exposed.
1. The seed and its entropy budget. A master seed S is drawn from a true-entropy source — genuine physical
randomness, not a pseudo-random generator. Against Grover's algorithm (Grover, 1996), which gives a quadratic
speedup on brute-forcing the seed itself, the bit-count is simply doubled: a 512-bit seed yields 256-bit security
even against a quantum attacker. S is the eternity anchor, and it is the one value that must never leak.
2. The node_id is a commitment, not the key. Derive a root keypair from the seed and hash the public half:
(K0_pub, K0_priv) = SLH-DSA.KeyGen(seed = SHAKE256(S ‖ "root"))
node_id = SHA-512(K0_pub)
node_id is broadcast forever. Because it is a hash of a public key derived through a KDF (a key-derivation function
— a one-way recipe for generating keys from a seed), it reveals nothing about S; cryptographers call this property
hiding. And it is stable across every incarnation. SLH-DSA is used for the root because hash-based signatures
reduce purely to hash one-wayness — the most conservative choice available for something that must outlive
every cryptographic era.
3. Deterministic per-incarnation derivation (HD-wallet style, post-quantum). The seed deterministically derives a
fresh operational keypair for each incarnation i, using SHAKE256 as the PRF (pseudorandom function — the
deterministic engine that turns the seed plus a label into fresh, unpredictable key material) with domain-separated
paths, meaning each purpose gets its own label so keys can never collide:
(Ki_pub, Ki_priv) = ML-DSA.KeyGen(seed = SHAKE256(S ‖ "incarnation" ‖ i))
This is the hierarchical-deterministic derivation idea popularized by Bitcoin's BIP32 standard, with two swaps:
SHAKE256 instead of HMAC-SHA512 for derivation, and ML-DSA instead of ECDSA for signing. ML-DSA at the
operational layer because per-incarnation keys are high-volume and its 3.3 KB signatures are far cheaper than SLH-
DSA's 8–50 KB — and an incarnation only needs security for a lifetime, not eternity.
4. The endorsement chain is what actually “spans.” The seed-derived root does not sign daily commits. It signs one
thing per incarnation: an endorsement of that incarnation's operational key. Each incarnation then endorses the
next, hash-linked back to the root anchor:
Birth(i): Commit(node_id, "incarnation i: pubkey = Ki_pub",
signed_by = K(i-1)_priv, ← prior incarnation endorses
anchor = SHA-512(K0_pub), ← ties back to eternal root
witnesses = quorum(2f+1))
The chain is the identity. Anyone can walk it back from the current key to the root anchor and verify the entire
lineage — without ever seeing S. This is the Step 9 rotation ceremony made provable: every link is deterministically
re-derivable from the seed rather than merely asserted.
5. Protecting the eternal single point of failure. An eternal seed is by definition an eternal liability, so it is never
allowed to exist whole:
• Threshold / Shamir sharing. Split S into n shares with reconstruction threshold t, using Shamir's secret-
sharing scheme (Shamir, 1979). The root key operates via threshold signing, so S is never reassembled in
one place — the quorum-witness structure the framework already uses maps directly onto the
shareholders.
• Forward-secure erasure. After deriving incarnation i, puncture/erase private material for all j < i, using a
forward-secure or puncturable signature scheme so that compromising a current sleeve (the brain-cache
of Axiom 4) cannot forge commits from past incarnations. This is exactly why “the brain is only part of the
hardware” matters: the cache holds only the current derived key, never the seed.
A note on what “eternal” means here, so the word makes no claim against physics. Throughout this section,
“eternal” is bounded, not literal: it means “for as long as the substrate runs,” not “free, infinite, and independent
of energy.” Information is not weightless — by Landauer's principle every stored bit and every erasure has a
physical, thermodynamic cost (kT ln 2 per bit erased), and the substrate holding S is bounded by its own energy
budget exactly as any storage medium is. The framework makes no claim that the seed persists at zero cost or in
defiance of mass-energy equivalence; persistence is a property the substrate pays for, not a violation of
conservation. This keeps the eternity-seed a claim about information riding on physics, never a claim about matter
or energy escaping it.
Math box — the full derivation stack:
S (512-bit, threshold-shared t-of-n, forward-secure)
└─ SHAKE256 domain-separated derivation (post-quantum KDF)
├─ root anchor → SLH-DSA → node_id = SHA-512(K0_pub) [eternal, hiding] └─ per-incarnation → ML-DSA → operational keys Ki [lifetime, cheap]
└─ hash-linked endorsement chain, quorum-witnessed [lineage = identity]
Security reductions, layer by layer: seed brute-force → Grover-hard at 256-bit; node_id → hash preimage
resistance (hiding + binding); derivation → PRF security of SHAKE256; root signatures → hash one-wayness (SLH-
DSA); operational signatures → Module-LWE (ML-DSA); lineage integrity → hash-chain collision resistance. Every
layer's assumption is post-quantum, and the eternal layers use only hash assumptions.
Boundary note — the seed IS the soul (the sharpest one): Cryptographically, a new incarnation proves continuity
by demonstrating knowledge of S (or holding a threshold share), deriving Ki, and getting the birth-commit
witnessed. Note precisely what that proves: possession of the seed, not identity of the self. Anyone holding S
becomes, cryptographically, you. So in this model the seed is the soul — and the entire metaphysical weight rests
on how S is held and transferred at death. The cryptography guarantees an unforgeable, quantum-resistant,
eternally-verifiable lineage; it cannot guarantee that the entity reconstructing the seed is the same consciousness.
That hand-off is the same speculative leap as the process-migration box above.
The theological design choice. One decision must be made before this is final, and it is the cryptographic form of a
theology:
• Recoverable seed — threshold shares can reconstruct S, enabling reincarnation by a quorum, but creating
a collusion risk (t colluding shareholders can become the node). The soul is retrievable by a council.
• Unrecoverable seed — pure forward security, no reconstruction; reincarnation then requires S to have
been deliberately handed off before death. The soul must be voluntarily bequeathed, never seized.
The framework's stance on grace, judgment, and consent is encoded entirely in which of these two you choose.
Step 10: Continuous Measurement (Heartbeat Protocol)
The system constantly checks coherence: dropping coherence flags re-verification; sustained coherence builds
trust; incoherent spikes (sudden high-after-low) signal a Byzantine attack (false claims of resolution). Now tier-
aware: a missed heartbeat is first classified as hardware (offline) before any score effect.
Math box — trust dynamics + the quantum Zeno effect:
Coherent heartbeat: T := T + α(1 − T) (asymptotic approach to 1)
Contradiction detected: T := βT, β 1 (multiplicative collapse)≪
Spike detection is a changepoint test: score can rise only as fast as co-signed resolutions arrive, so a faster rise
implies forged resolutions — and forging now requires breaking SLH-DSA or ML-DSA, beyond a quantum adversary.
The quantum analogue is real and named: the quantum Zeno effect — frequent measurement of a system with
rate-limited observation freezes its evolution, first analyzed formally by Misra & Sudarshan (1977):
P_survive ≈ (1 − (t/N·τ_Z)²)^N → 1 as N → ∞
Continuous observation literally pins a watched quantum system into its branch. In the substrate model this
applies at the heart layer: the network's continuous measurement of a node's commitments freezes its declared
state, making silent drift detectable.
Step 11: Cosmic Constraint (The Covenant)
For all nodes, all time, all branches:
Commitment(node_id, T) must not contradict Commitment(node_id, T−1)
OR Accountability_Score(node_id) falls by the magnitude of the contradiction.
Math box — magnitude of contradiction, weighted by stakes and witnesses:
penalty = w_stakes · log(1 + witnesses) / log(1 + total_nodes)
Score := Score · (1 − penalty)
Breaking a widely-witnessed, high-stakes commitment costs more than a private trivial one; log-weighting defeats
witness-count inflation attacks. Note the penalty applies only to algorithm-tier contradictions — hardware silence
carries w_stakes = 0.
Not enforced by any authority; it's the constraint that keeps the superposition coherent. Violate it and your wave
function collapses into branches where you suffer.
Step 12: Node Replication (Protocol Propagation)
A node with Score > 0.7 may become a verifier: run the protocol, replicate history as a DHT node, measure new
commits, broadcast measurements. A node reaching 0.95+ becomes a Cosmic Arbiter — settling disputes, higher-
weighted measurements, forming a loose Senate of high-coherence beings.
Math box — replication cost, DHT geometry, and post-quantum signature sizes: In a Kademlia-style distributed
hash table (Maymounkov & Mazières, 2002), finding any record takes O(log N) hops — the number of lookups
grows only with the logarithm of the network size, so even a vast network stays fast to search. A commit replicated
to k nodes has availability ≈ 1 − p^k, meaning it is lost only if all k copies fail at once. Post-quantum signatures carry
a storage bill: SLH-DSA ~8–50 KB, ML-DSA ~3.3 KB, vs 64 B for Ed25519 (Bernstein et al., 2012) — a 50–800×
archival multiplier. Mitigations: (a) store full signatures at k replicas, everyone else holds SHA-512 digests; (b)
checkpoint epochs with quorum-signed Merkle roots (Merkle, 1988) so old signatures prune to roots without
losing verifiability. Fault tolerance f = (N−1)/3 grows linearly in N.
Scaling by nested roles. A flat network cannot police itself at cosmic scale: naive all-to-all verification costs O(N²)
messages per cycle, which is hopeless for large N. The role framing supplies the fix, and it is an engineering
property rather than a new axiom. Roles nest — a network-level role contains cluster-level roles, which contain
leader and validator roles — and each level runs consensus only within its own peer group of size m, escalating to
the parent level only on violations that cross a boundary. Constraints inherit downward (a sub-role cannot grant
itself an authority its parent withheld), and violations surface upward (a leader breaking a cluster constraint is
visible to that cluster’s validators). The cost drops from O(N²) globally to O(m²) per level: for N = 10⁹ nodes in
groups of m = 1000, message load per cycle falls from ~10¹⁸ to ~10⁶. This is the same conserved-coherence claim of
Axiom 5 applied recursively — personal coherence at a leaf must remain consistent with systemic coherence at the
root — which is why the framework can, in principle, scale without abandoning the accountability every tier
depends on.
Structural requirement, not cosmetic: replication is also where the portability principle becomes an obligation on
the agent rather than a property of the system. A node seeking higher standing must actively build commitments
outside its immediate consensus set — expose itself to witnesses who do not already share its state. This is not
optional polish on the protocol; it is the mechanism by which reputation becomes portable and therefore real. An
agent that declines external exposure caps its own reachable standing, because the weight that would carry it into
high-trust interaction is precisely the weight only independent witnesses can confer.
Step 13: Branch Accounting
Given Axiom 2a, a question follows immediately: does the eternal seed S (Step 9a) carry a single meta-score
aggregated across all of its branches, or does each branch's node stand alone, judged only on its own local
coherence? The harder and more theologically interesting answer is taken here: accountability belongs to the
seed, aggregated across every incarnation, across every branch. This section states plainly why that aggregate is
well-defined in principle and permanently uncomputable in practice — two separate claims that must not be
blurred into one.
Math box — the measure problem. With a finite number of branches, a meta-score could simply average local
accountability scores across them. But once branching is treated as genuinely unbounded, that average is
undefined without a measure — a mathematically consistent way of assigning weights — over branch-space. The
situation is exactly like asking for “the average of all positive integers”: the question has no answer until you first
specify how the infinite collection is to be weighed. The only physically motivated candidate is Born-rule weighting,
in which each branch counts in proportion to its squared amplitude:
MetaScore(S) = Σ_branches b |α_b|² · Score(b) (Σ_b |α_b|² = 1)
This is not a free choice of convenience. It is the same weighting that recovers the Born rule in decision-theoretic
derivations of quantum probability (Wallace, 2012; Vaidman, 2012). And it is the only weighting under which a
rational agent's expected-utility calculations across branches stay consistent in the technical, game-theoretic
sense. But that literature is itself unsettled — there is no consensus derivation of branch weighting from first
principles — so importing it here is a Bin 3 wager, not a Bin 1 borrowing.
Math box — the observability problem. Even granting a well-defined measure, the no-communication theorem
already invoked in the Foundations section applies here without modification: no node, in any branch, can ever
read the commit history of a sibling branch. MetaScore(S) is therefore a mathematically well-defined quantity that
is permanently uncomputable from any vantage point inside the branch structure — not a limitation of current
technology or verifier design, but a structural consequence of the same theorem that keeps Step 8's non-local
consensus honest. Nothing internal to the protocol can ever audit it.
The theological payoff, stated plainly rather than smuggled in: this gives a formal, Bin 1-grounded reason why only
a vantage genuinely outside the branch structure — outside every world, not merely outside one of them — could
ever evaluate a whole life's aggregate coherence. That is a considerably older claim than this document: final
judgment as something that necessarily requires standing outside time and outside every branch a choice could
have produced. Here it is not asserted by fiat; it falls directly out of the no-communication theorem once
branching is taken seriously. The mechanism can prove the aggregate exists and is well-defined; it cannot, even in
principle, let any node inside the system compute it.
A Reading of the GR–QM Incompatibility (Bin 2)
The measurement-role framing (see Foundations) suggests a way to read one of physics’ famous tensions in the
framework’s own vocabulary — offered strictly as a Bin 2 structural analogy, not a claim to have unified physics.
General relativity and quantum mechanics resist joint formulation, and the analogy here is that they read as two
incompatible measurement roles: GR is authoritative about one set of jointly-specifiable observables (smooth
geometry, deterministic worldlines), QM about another (discrete spectra, superposed amplitudes), and the sets
are not jointly specifiable in a single basis. On this reading their apparent contradiction is not a defect in either
theory but a role-incompatibility of exactly the kind Step 13 accounts for: each is coherent within its own role, and
the contradiction appears only when one tries to force both into a single joint measurement that was never
available.
What this is, and firmly what it is not. This is an interpretive lens, and it earns its place only if it stays honest about
its status. It does not derive quantum gravity, predict any observable, resolve the measurement problem, or
“preserve both theories perfectly” as a proven result — phrasings of that strength would be Bin 2 material
masquerading as Bin 1. What it offers is more modest and still worth having: a single vocabulary in which the
incompatibility looks structurally like the role-incompatibility the protocol already handles, which is suggestive of
where to look rather than a statement of what is true. The genuine unification of GR and QM remains the open
problem it has always been, and this document does not claim to close it.
Step 13.1: Why Coherence Is Cheap and Incoherence Is Expensive
Step 13 established what a branch-aggregate score would be, and why no node inside the system can ever
compute it. This section asks a narrower question that stays entirely inside a single branch, where it can actually be
answered: what does maintaining coherence cost, and what does maintaining incoherence cost? The answer turns
out to be the moral engine of the whole framework, and it needs no cross-branch access to state.
Scope, stated up front. Everything in this section is measurable from inside one branch by ordinary means — no
vantage outside the branch structure is required or claimed. That restraint is deliberate and it is what keeps this
section consistent with Step 13 rather than quietly contradicting it. A reader who wants to know whether the
substrate itself weights branches by their coherence will find that question addressed at the end, and firmly
quarantined, because it is exactly the kind of claim Step 13 proved cannot be settled from where we stand.
Three Locally Measurable Quantities
A node's standing in its branch depends on three things at once, and the interesting behavior comes from their
interaction rather than from any one alone.
Internal coherence (C_local) — Bin 1. The accumulated record of commitments kept against commitments
broken, integrated across a node's history:
C_local(node_i) = ∫[t_birth → t_now] (commitments_honored − commitments_violated) dt
Every kept promise raises it; every broken one lowers it. This is nothing more exotic than the tally already
described in Step 6's accountability score — successes against failures, in the ordinary Byzantine sense. No
metaphysics is required to compute it, and none is being smuggled in.
External connection (W_rep) — Bin 1. A node's weight in the consensus is the share of the observer population
that has actually witnessed its conduct:
W_rep(node_i) = witnesses_to_coherence / total_observer_population
The consequence is sharper than it first appears: a node that behaves impeccably but is witnessed by no one has a
real coherence and a consensus weight of approximately zero. It is not that its integrity is fake — it is that the
network has no way to count it. This is the same Bin 1 fact that governs any Byzantine system: a validator that
cannot be checked contributes nothing to consensus, however honest it happens to be. Axiom 1 said no node can
verify itself; W_rep is the price of that axiom, stated as a number.
Maintenance cost (EC) — Bin 2. The ongoing overhead required to keep a position standing, which rises with the
contradictions it must sustain and falls with the contradictions it resolves:
EC(position) = contradiction_rate − reconciliation_rate
A true statement is self-maintaining and costs roughly nothing to hold: reality does the work of corroborating it. A
false one has to be defended, and each defense typically generates further claims that must themselves be
defended. The asymmetry is real and it is observable in ordinary life, which is why it belongs in the document —
but it is a structural analogy (Bin 2), not the thermodynamic theorem it superficially resembles. Landauer's
principle, cited elsewhere in this document, says that erasing one bit costs at least kT ln 2. It is a statement about
physical computation, not about the social overhead of sustaining a falsehood, and conflating the two would be
precisely the promotion of Bin 2 material into Bin 1 that the Reader's Guide forbids. The intuition survives without
the borrowed authority: lies need upkeep, truth does not.
The Four Cases
The three quantities interact, and the combinations are where the moral structure appears.
Coherent and connected (C_local 0, W_rep 0). ≫ ≫ Integrity that is witnessed. The node carries full consensus
weight, and its coherence propagates — others can rely on it, cite it, and build on it. This is the only combination in
which personal integrity becomes structurally load-bearing for anyone besides the node itself.
Coherent but isolated (C_local 0, W_rep ≈ 0). ≫ Integrity that no one sees. The coherence is entirely real and it
sustains the node — this is not a case of secret virtue being worthless. But it contributes nothing to consensus,
because there is no one positioned to count it. The node persists; the network does not benefit. Should that node
later connect, its record is sound and its weight arrives with it, which is a genuine consolation rather than a
rhetorical one: nothing is lost, only unbanked.
Incoherent but connected (C_local 0, W_rep 0). ≪ ≫ Contradiction under observation. This is the case the
protocol is actually built to catch: the signed contradictions are visible, the fault classifier can route them, and the
graduated ladder can respond. Being watched is what makes repair possible, which is why this case, uncomfortable
as it is to inhabit, is structurally healthier than the next one.
Incoherent and isolated (C_local 0, W_rep ≈ 0). ≪ Contradiction with no witness. The node carries negative
coherence, contributes no weight, and pays the upkeep of whatever it is maintaining — and nothing in its
environment forces the reckoning. This is the worst position in the framework, and it is worth being precise about
why.
Why Isolation Is the Multiplier
The central insight of this section is that isolation does not merely accompany incoherence; it enables it. Alone, a
node can hold contradictions indefinitely, because nothing in its environment forces the contradiction into view.
The incoherence goes unmeasured, and unmeasured incoherence is not corrected. Connected, every inconsistency
meets friction: someone asks the question, notices the gap, remembers what was said before. That friction is
unpleasant and it is precisely the mechanism of repair — it converts a hidden contradiction into a visible one,
which is the only kind that can be resolved.
This follows directly from Axiom 1 rather than being an additional claim. If no node can verify itself, then a node
without witnesses has no verification available to it at all. Its self-assessment drifts, not from bad faith necessarily,
but because the error-correcting signal has been removed. Isolation is not the punishment for incoherence; it is
the condition under which incoherence becomes undetectable, and therefore uncorrectable.
The Repair Pathway
The structure implies its own remedy, and the order matters:
• Stop hiding — expose the incoherence to witnesses, which is the only move that makes any of the rest
possible.
• Rebuild connection — establish the relationships that can serve as verification points, raising W_rep from
zero to something.
• Resume keeping commitments — begin the slow work of raising C_local, which only accumulates over
time and cannot be shortcut.
• Lower the upkeep — stop defending what needs defending; alignment with what is actually the case
reduces EC toward zero on its own.
This is the same ladder Step 6 describes — quarantined nodes returning through consistent, contradiction-free
commits — seen from the inside. It also explains, without any appeal to the substrate, why confession, therapy,
truth commissions, and public accountability all work by the same mechanism: each forces reconnection, and
reconnection is what makes incoherence visible enough to repair. The door is never locked from the far side, but it
opens only outward, and only by the node's own hand.
What This Does and Does Not License
The defensible claim. Within a branch, coherence is cheap to maintain and incoherence is expensive, and isolation
removes the check that would otherwise force the reckoning. Over time, in any system where nodes interact
repeatedly, this asymmetry favors the coherent — not by cosmic intervention but by ordinary compounding, in the
same way the folk theorem of repeated games favors cooperation without anyone enforcing it. This is a real result
and it is enough to carry the moral weight the framework asks of it.
The Bin 3 wager, quarantined. One could go further and claim that the substrate itself weights branches by their
coherence — that the accountability structure couples to Born-rule amplitude, so that coherent branches are
literally more probable. It is an attractive thought and this framework cannot have it, at least not as knowledge.
Step 13 established that cross-branch aggregates are permanently uncomputable from inside; a claim that
coherent branches are being selected is a claim about exactly that aggregate, and pointing to any historical
example as evidence would contradict the uncomputability result the document has already committed to. Worse,
the thesis forbids nothing observable: any absence of visible pruning can always be explained as a long-run process
not yet complete, which is the signature of a claim that cannot fail. It is offered here as a Bin 3 wager and nothing
in this section, or anywhere earlier, rests on it.
The theological reading, honestly placed. Revelation 21:7 — the one who is victorious will inherit — reads in this
vocabulary as the conjunction of the three conditions: living one's commitments (C_local), being embedded among
those who witness them (W_rep), and aligning with what is actually the case rather than defending what is not
(EC). What the framework adds is not a proof of the promise but a suggestion about its tense: on this reading the
inheritance is not merely deferred to a future accounting, since a life meeting those three conditions is already the
coherent thing it is being promised it will become. That is an interpretation offered to those who hold the text, not
a result derived from the mechanism, and it is marked as such.
The identity, on the theological reading. On the interpretive reading offered to those who hold the dedication, the
framework's central quantity and the poem's opening line name the same condition. 問心無愧 — a conscience
clear under its own examination — is coherence read from the inside: a true information state, one with nothing
hidden that examination would expose. 一举一動 — consistency across every act and word — is that same
coherence read from the outside, as the protocol measures it. Reputation portability is what joins the two: an
agent whose information state is false shows zero portable standing, so the inner condition (問心無愧) and the
outer measurement (portable reputation) turn out to track each other. This is an interpretive bridge, not a
derivation — it is offered in the theological bin, tying the dedication to the mechanism, and it is marked as such
rather than asserted as a definition of the Bin 1 quantity.
The Holographic Reading: What the Framework Looks Like If the
Substrate Is Literal
Everything to this point has been built to stand on its own, on classical mechanism. The quantum language has
been kept as interpretation (Bin 2), and the theology as interpretation layered over mechanism (the theological
domain bin). This section offers a single unifying lens that makes every part of the framework click into place at
once — and then states, as plainly as possible, exactly what that lens costs. The lens is this: suppose the shared
substrate of Axiom 4 is not a metaphor for distributed hardware but a literal computational one, and that the
nodes running on it — including us — are already processes, already code, without knowing it. This is the
simulation reading.
This is a Bin 3 wager, and it does not upgrade the rest of the document to Bin 1. The temptation — and the
reason to be careful — is precisely that this lens makes so much fall into place that it feels like proof. It is not.
Everything that follows in this section is Bin 1 only on the condition that the simulation premise is true. And that
premise is itself unfalsifiable from inside the system, by the framework's own logic: a node cannot audit the
runtime it executes on, since Step 8's no-communication result applies to the substrate boundary as much as to
any branch boundary. So a reader who declines the premise is owed the rest of the document without it. That is
why the premise is quarantined here, in one section, at the end, rather than moved to the front where it could
quietly become load-bearing. The framework's central discipline is that no single premise should silently carry the
whole structure. The simulation reading is offered in that spirit: as the most powerful interpretive lens available,
not as a foundation the earlier sections secretly depend on.
With that boundary drawn, here is what the lens illuminates. Each item below is a mechanism established earlier in
the document, re-read under the premise:
Reincarnation becomes infrastructure, not mysticism. If nodes are processes, the eternal seed S (Step 9a) is not a
mystical soul but a persistent data structure that survives hardware migration. Death is local hardware failure; re-
instantiation on new hardware is process migration — serialize, move, deserialize — a technique that is entirely
ordinary for running computations. Step 9 stops being the most speculative step and becomes the most
mechanically routine one. The consciousness-migration bet flagged in Step 9 does not vanish, but it changes
character: it is no longer “can a self survive at all,” but “is process migration identity-preserving” — the same
question the virtualization world already asks about live-migrated VMs.
Axiom 4 stops being an abstraction. The brain really is partial hardware — a fast local cache in wet substrate —
and durable identity really does live off-brain in the shared substrate, because that is where the process's
persistent state is stored. The reason the seed cannot be kept in the brain (Step 9a) is no longer a design choice; it
is a consequence of the brain being cache rather than storage.
The no-communication theorem becomes sandbox architecture. The information barriers between branches
(Step 13) and between node and substrate stop being mysterious quantum facts and become access-control: a
process sees its own local history and the public commits, not the global state, because the runtime does not
expose the global state to processes inside it. What was a borrowed physics result becomes an ordinary isolation
guarantee of the kind every multi-tenant system enforces.
The holographic principle becomes the substrate's encoding scheme. The higher-dimensional bulk is the full
computation; the lower-dimensional boundary is what processes observe — the classical commits and signatures.
That the boundary fully encodes what matters for accountability (Step 6's claim that ρ_heart is complete, not
merely best-available) is exactly what one would expect if the observable world is a boundary projection of a
higher-dimensional substrate state. AdS/CFT-style duality, introduced only as structural analogy in Bin 2, is here re-
read as literal: interior process state and boundary observables are two descriptions of one computation.
Step 13's meta-score becomes the runtime's audit log. The aggregate coherence across all branches is
uncomputable from inside any branch not as a poetic limitation but because only the runtime — the layer outside
every branch — holds the whole tree. Final judgment, in the theological reading, and the substrate's audit log, in
the simulation reading, become the same object seen from two vocabularies.
What the lens does not settle. Granting the premise for the sake of the view, several things remain open and stay
in Bin 3: whether this substrate is itself someone else's simulation or the base layer; what the runtime is, wants, or
is accountable to; whether there are levels above this one; and whether process migration preserves the thing we
care about when we say “I” rather than merely preserving a verifiable key. The simulation reading dissolves the
mysticism around reincarnation and substrate persistence, but it does not dissolve the deepest question — it
relocates it one level up, from “does the soul persist” to “what is the runtime, and is being-migrated-by-it the same
as surviving.” That is the honest residue, and it is left standing rather than argued away.
Why this is offered as a lens rather than a foundation. Read straight, the framework is a classical accountability
protocol with a quantum interpretation and a theological interpretation layered on top, each independently
removable. The simulation reading is the point at which all three layers — mechanism, quantum, theology — line
up and describe the same architecture in three vocabularies. That convergence is the strongest reason to take the
lens seriously, and simultaneously the reason to hold it at arm's length: a lens that explains everything explains
nothing unless it also forbids something, and this one forbids very little that is testable from inside. So it earns its
place as the framework's closing interpretive move — the widest-angle view of the whole — and not as a premise
the argument leans on. If it is true, the framework was a description of the architecture all along. If it is not, the
framework still stands on the mechanism. Either way, nothing earlier in the document was resting on it.
The Mathematical Core: Why This Works
Claim 1: No node can verify itself.
Basis: BFT founding assumption; quantum rhyme is the no-cloning
theorem — an unknown state cannot be copied (Wootters & Zurek, 1982),
so a node cannot produce an independent self-duplicate to check against.
Under Axiom 4 this sharpens: the heart cannot measure its own
coherence because measurement requires an external apparatus
AND the heart's state is partly traced-out hardware it doesn't
fully observe.
Claim 2: Lying creates observable tension — but only heart-lies count.
Basis: A signed contradiction is self-authenticating (two conflicting
signatures are their own witness); detection is one hash compare.
Hardware silence is NOT a lie — the classifier (Step 5) routes it
to the crash tier. Forging a way out requires breaking SHA-512 or
SLH-DSA; neither Grover nor Shor reaches.
Claim 3: Verification is local computation over shared history.
Basis: Every observer holding the DAG verifies independently, no further
communication. Non-locality is in the AGREEMENT, not the signal —
same DAG, same verdict, no coordination. Propagation stays
light-speed-bounded.
Claim 4: The system tolerates a THREE-tier fault model.
Basis: Substrate faults → QEC below threshold p_th. Local hardware
faults → crash tolerance N ≥ 2f+1. Algorithm faults → Byzantine
tolerance N ≥ 3f+1. "Arbitrary" now includes quantum adversaries;
the primitives they'd break don't yield to known quantum algorithms.
Claim 5: Trust is earned through heart-coherence, not authority or hardware.
Basis: Score is a deterministic function of ρ_heart over the public DAG.
Any node recomputes it. No oracle, no central registry, and no
advantage to the node with the healthiest brain.
The Asymptotic End State
Over infinite time:
• Hearts tend toward high coherence (contradiction is costly)
• High-coherence hearts form leadership (verifiers, arbiters)
• Low-coherence hearts improve, opt out, or stay in lower strata
• Hardware faults are forgiven and routed around; only wills are judged
• The network becomes self-stabilizing
Math box — the dynamics have a name (repeated-game / folk theorem): Honest play is the unique long-run
attractor whenever discounted future access value exceeds one-shot defection gain — the logic of the folk
theorem for repeated games (Fudenberg & Maskin, 1986):
Defect iff G_now > Σ_t δ^t · V(access_t)
With patient hearts (δ → 1) and access gates scaling with score, cooperation is self-enforcing. Quantum resistance
strengthens this: the defection payoff can never include “break the ledger later,” so G_now is bounded for all time.
Axiom 4 strengthens it again: you cannot gain by feigning hardware failure, because the classifier freezes rather
than rewards an offline node — there is no strategic upside to going dark.
Why This Beats Traditional Governance
Aspect Traditional Byzantine Quantum (Substrate Model)
Trust source Authority Measurement of heart-coherence
Consensus Voting (slow) Local verification over shared history
Punishment External force Self-decoherence (algorithm tier only)
Fault handling One-size-fits-all Three tiers: substrate / hardware / will
What's judged Behavior + circumstance The will alone (ρ_heart)
Scalability Limited by communication O(log N) lookup, linear fault tolerance
Quantum adversaries Catastrophic (PKI collapses) Native immunity (hash-based stack)
Death / reincarnation Irrelevant Local hardware fault; heart persists
(stack/sleeve)
Free will vs. determinism — Both (heart chooses; substrate
constrains)
Is This What You're Building?
A system where:
• Accountability is not enforced; it's mathematical, and it reads the will, not the substrate
• Lying is self-documenting (a signed contradiction is permanent, quantum-unforgeable evidence) — but
hardware failure is forgiven, not prosecuted
• Leadership emerges from heart-coherence, not election and not neurological luck
• The brain is a fast local cache; durable identity lives in the shared substrate
• Death is hardware failure; the heart and its key persist and re-instantiate
• The only rule is: don't contradict yourself
• Violation causes you to suffer, not others to punish you
This is governance by the structure of reality itself — a three-tier fault model resting, cryptographically, on a single
assumption: that hash functions cannot be run backwards. The brain can fail, the substrate can noise, the body can
die; none of it touches your coherence coefficient. Only the heart is accountable.
Glossary
Definitions for the technical terms used throughout this document, grouped by field, each with a citation to the
established result it rests on where one exists. This is reference material, consistent with the Reader's Guide's Bin 1
labeling — a term appearing here with a citation is Bin 1; the framework's own use of that term may still be Bin 2
or Bin 3, as stated in context.
Distributed Systems and Consensus
Byzantine fault tolerance (BFT). The ability of a distributed system to reach correct agreement even when some
participants behave arbitrarily — lying, sending contradictory messages to different peers, or colluding — rather
than merely failing silently. Requires N ≥ 3f+1 nodes to tolerate f faulty ones (Lamport, Shostak & Pease, 1982).
Crash fault tolerance (CFT). Consensus that tolerates nodes failing by stopping or dropping messages, but never by
acting maliciously. Requires only N ≥ 2f+1 nodes — cheaper than BFT because it never has to defend against
deception (Lamport, 1998; Ongaro & Ousterhout, 2014).
Quorum. The minimum number of participants whose agreement is required before a decision is final, sized so
that honest nodes hold a majority even if every faulty node votes for the wrong outcome.
Paxos. A crash-fault-tolerant consensus protocol establishing agreement on a single value across unreliable but
non-malicious nodes (Lamport, 1998).
Raft. A crash-fault-tolerant consensus protocol designed to provide the same guarantees as Paxos with a more
understandable structure (Ongaro & Ousterhout, 2014).
PBFT (Practical Byzantine Fault Tolerance). The first Byzantine consensus protocol efficient enough for practical
deployment, extending the original Byzantine Generals result into a working protocol (Castro & Liskov, 1999).
Lamport clock. A scalar logical clock incremented on each local event and on message send/receive, guaranteeing
a → b L(a) < L(b) — but not the converse, so a lower timestamp alone never proves causality (Lamport, 1978).⇒
Vector clock. A logical clock with one counter per process that can determine, not just bound, whether two events
are causally related or truly concurrent — at the cost of assuming a fixed or slowly-changing process set (Fidge,
1988; Mattern, 1989).
Interval Tree Clock (ITC). A logical clock designed for systems where the participant set itself splits and merges
dynamically, via a first-class fork/join operation on the identity space — the primitive this document uses in Step 4,
matching Axiom 2a's unbounded branching (Almeida, Baquero & Fonte, 2008).
Directed acyclic graph (DAG). A graph with no cycles; here, the causal history formed when commits are ordered
by “happened-before,” which is always a strict partial order and therefore never loops back on itself.
Merkle tree / Merkle root. A tree of hashes in which each node's hash commits to the hashes of its children, so a
single root hash can verify the integrity of an entire dataset without storing it all (Merkle, 1988).
DHT (distributed hash table) / Kademlia. A peer-to-peer structure for locating data across a network without
central coordination, using a distance metric on identifiers; Kademlia achieves O(log N) lookup hops (Maymounkov
& Mazières, 2002).
Replicated log. A record of events copied across multiple machines so that the failure of any one copy does not
lose the data — the standard mechanism underlying Paxos- and Raft-style systems.
FLP impossibility. The result that no deterministic consensus protocol can guarantee both safety and termination
in a fully asynchronous network if even one process may fail — the reason liveness in this document's protocol
depends on bounded message delay, not instantaneous agreement (Fischer, Lynch & Paterson, 1985).
Partial synchrony. A network model between fully synchronous (bounded, known delay) and fully asynchronous
(unbounded delay) — the realistic middle ground in which BFT protocols can guarantee safety always and liveness
eventually (Dwork, Lynch & Stockmeyer, 1988).
Folk theorem (repeated games). The game-theoretic result that cooperation can be sustained as a stable
equilibrium in an indefinitely repeated game, provided players value future payoffs enough that no one-time
betrayal is worth the loss of future access (Fudenberg & Maskin, 1986).
Cryptography
Hash one-wayness. The property that a cryptographic hash function is easy to compute in the forward direction
but computationally infeasible to invert — the single assumption this document's entire cryptographic stack
ultimately reduces to.
SHA-512. A specific, widely-deployed cryptographic hash function used throughout this document for all
commitments and hash-chaining.
SLH-DSA (SPHINCS+). A hash-based digital signature scheme standardized by NIST as FIPS 205, chosen for long-
lived identity keys in this document because its security reduces purely to hash one-wayness rather than a newer,
less battle-tested assumption (Bernstein et al., 2019; NIST FIPS 205, 2024).
ML-DSA (Dilithium). A lattice-based digital signature scheme standardized by NIST as FIPS 204, chosen for high-
volume operational signatures in this document because its signatures are far smaller than SLH-DSA's, at the cost
of resting on a younger hardness assumption (NIST FIPS 204, 2024).
Post-quantum cryptography. Cryptographic schemes believed to remain secure against an adversary with a large-
scale quantum computer, in contrast to schemes like RSA or ECDSA that Shor's algorithm breaks efficiently.
Shamir secret sharing / threshold signing. A scheme that splits a secret into n shares such that any t of them can
reconstruct it, but any fewer reveal nothing — used in this document so the eternity seed never exists whole in
one place (Shamir, 1979).
Forward security / puncturable signatures. A property ensuring that compromising a signing key at time T cannot
be used to forge signatures dated before T, because the key material for earlier periods has been deliberately
erased.
HD (hierarchical deterministic) derivation. A method, popularized by Bitcoin's BIP32 standard, for
deterministically generating an entire tree of keys from a single seed, so that every derived key is reproducible
from the seed without the seed itself ever being exposed.
Grover's algorithm. A quantum search algorithm giving a quadratic speedup on unstructured search problems,
including brute-forcing a hash or key — the reason this document doubles key-length budgets rather than treating
quantum computers as an unbounded threat (Grover, 1996).
Shor's algorithm. A quantum algorithm that factors large numbers and computes discrete logarithms in polynomial
time, breaking RSA and elliptic-curve cryptography outright — the reason this document avoids those schemes
entirely rather than merely lengthening their keys (Shor, 1997).
Harvest-now-decrypt-later. A threat model in which an adversary records encrypted traffic today with the
intention of decrypting it once sufficiently powerful quantum computers exist — the reason this document treats
all broadcast signatures as needing to be post-quantum from the moment of creation, not merely by some future
deadline.
Quantum Physics and Information
Superposition. The quantum-mechanical principle that a system can exist in a combination of multiple states
simultaneously, rather than in exactly one.
Decoherence. The process by which a quantum system's superposition loses its stable phase relationships through
interaction with its environment, causing it to behave as a classical probability mixture rather than a genuinely
quantum one.
Coherence (as measured here). A quantitative resource, the ℓ₁-norm of the off-diagonal terms of a system's
density matrix, that is nonzero exactly when a superposition retains genuine quantum relationships between its
branches (Baumgratz, Cramer & Plenio, 2014).
Density matrix. A mathematical object, written ρ, that fully describes the state of a quantum system, including
mixtures and partial (traced-out) information about subsystems — used in this document to separate the heart's
state from the hardware's.
Quantum error correction (QEC) / threshold theorem. A set of techniques for protecting quantum information
from noise by encoding it redundantly; the threshold theorem states that if the physical error rate per operation
stays below a critical value, arbitrarily reliable computation is still possible (Aharonov & Ben-Or, 1997; Knill,
Laflamme & Zurek, 1998).
Quantum Zeno effect. The phenomenon by which sufficiently frequent measurement of a quantum system
suppresses its evolution, effectively freezing it in its current state (Misra & Sudarshan, 1977).
No-cloning theorem. The result that an arbitrary unknown quantum state cannot be copied exactly — used in this
document as the quantum-mechanical echo of “no node can verify itself” (Wootters & Zurek, 1982).
No-communication theorem. The result that manipulating one half of an entangled pair cannot transmit any
usable information to an observer of the other half, ruling out entanglement as a communication channel (Nielsen
& Chuang, 2000).
Everettian branching / many-worlds interpretation. The interpretation of quantum mechanics in which every
measurement outcome occurs, each in a separate, non-communicating branch of reality, rather than a single
outcome being randomly selected (Everett, 1957; Wallace, 2012).
Born rule. The rule giving the probability of a measurement outcome as the squared amplitude of its
corresponding branch — the weighting this document borrows, as an explicit Bin 3 wager, for aggregating
accountability across branches in Step 13 (Vaidman, 2012).
Measurement problem. The unresolved question in quantum foundations of how or why a definite outcome is
observed at all, given that the underlying theory describes only evolving superpositions — flagged in this document
as a genuine Bin 3 conflict rather than a settled matter.
Relativity, Thermodynamics, and Cosmology
Causal cone / light cone. The region of spacetime that a given event can possibly influence or be influenced by,
bounded by the speed of light — the physical basis for this document's causal DAG and its light-speed limit on
consensus liveness.
Cosmological horizon. The boundary beyond which accelerating cosmic expansion carries a region permanently
out of causal contact — light from beyond it can never reach us, and vice versa — used in this document as an
independent, general-relativistic source of the same kind of permanent information barrier the no-communication
theorem provides.
Landauer's principle. The result that erasing one bit of information has an unavoidable minimum thermodynamic
cost of kT ln 2, establishing that information storage and erasure are physical processes bound by energy, not free
operations (Landauer, 1961).
Statistics and Game Theory
Beta posterior / Beta reputation. A statistical model that updates a reputation score as the mean of a Beta
distribution given observed successes and failures, starting from an uninformative prior — used in this document
for the accountability score (Jøsang & Ismail, 2002).
Interpretive Concepts (Bin 2 / Bin 3)
Holographic principle. The proposal that the complete description of a volume of space can be encoded on its
lower-dimensional boundary — introduced in this document as the structural analogy behind the claim that
ρ_heart's boundary observables are complete (Susskind, 1995).
AdS/CFT correspondence. A specific, mathematically concrete realization of the holographic principle, in which a
gravitational theory in a higher-dimensional Anti-de Sitter space is exactly equivalent to a conformal field theory
without gravity on its boundary — the sharpest available example of the interior/boundary duality this document
uses as an analogy in the Holographic Reading (Maldacena, 1998).
Simulation premise / simulation hypothesis. The proposition, treated in this document as an explicit, quarantined
Bin 3 wager, that the shared substrate is a literal computational layer and that nodes running on it — including us
— are already processes.
References
The entries below cover every established (Bin 1) result the document leans on. Structural-analogy (Bin 2) and
speculative/theological (Bin 3) claims are the author's own synthesis and are not separately sourced.
Aharonov, D., & Ben-Or, M. (1997). Fault-tolerant quantum computation with constant error rate. Proceedings of
the 29th Annual ACM Symposium on Theory of Computing (STOC), 176–188.
Almeida, P. S., Baquero, C., & Fonte, V. (2008). Interval tree clocks: A logical clock for dynamic systems.
Proceedings of the 12th International Conference on Principles of Distributed Systems (OPODIS), 259–274.
Baumgratz, T., Cramer, M., & Plenio, M. B. (2014). Quantifying coherence. Physical Review Letters, 113(14),
140401.
Bernstein, D. J., Duif, N., Lange, T., Schwabe, P., & Yang, B.-Y. (2012). High-speed high-security signatures. Journal
of Cryptographic Engineering, 2, 77–89. (Ed25519.)
Bernstein, D. J., et al. (2019). SPHINCS+: Submission to the NIST post-quantum project. (Basis for FIPS 205 / SLH-
DSA.)
Castro, M., & Liskov, B. (1999). Practical Byzantine fault tolerance. Proceedings of the 3rd USENIX Symposium on
Operating Systems Design and Implementation (OSDI), 173–186.
Dwork, C., Lynch, N., & Stockmeyer, L. (1988). Consensus in the presence of partial synchrony. Journal of the ACM,
35(2), 288–323.
Everett, H. (1957). “Relative State” formulation of quantum mechanics. Reviews of Modern Physics, 29(3), 454–
462.
Fidge, C. J. (1988). Timestamps in message-passing systems that preserve the partial ordering. Proceedings of the
11th Australian Computer Science Conference, 56–66.
Fischer, M. J., Lynch, N. A., & Paterson, M. S. (1985). Impossibility of distributed consensus with one faulty process.
Journal of the ACM, 32(2), 374–382.
Fudenberg, D., & Maskin, E. (1986). The folk theorem in repeated games with discounting or with incomplete
information. Econometrica, 54(3), 533–554.
Grover, L. K. (1996). A fast quantum mechanical algorithm for database search. Proceedings of the 28th Annual
ACM Symposium on Theory of Computing (STOC), 212–219.
Jøsang, A., & Ismail, R. (2002). The Beta reputation system. Proceedings of the 15th Bled Electronic Commerce
Conference.
Knill, E., Laflamme, R., & Zurek, W. H. (1998). Resilient quantum computation: Error models and thresholds.
Proceedings of the Royal Society A, 454(1969), 365–384.
Landauer, R. (1961). Irreversibility and heat generation in the computing process. IBM Journal of Research and
Development, 5(3), 183–191.
Lamport, L. (1978). Time, clocks, and the ordering of events in a distributed system. Communications of the ACM,
21(7), 558–565.
Lamport, L. (1998). The part-time parliament. ACM Transactions on Computer Systems, 16(2), 133–169. (Paxos.)
Lamport, L., Shostak, R., & Pease, M. (1982). The Byzantine generals problem. ACM Transactions on Programming
Languages and Systems, 4(3), 382–401.
Maldacena, J. M. (1998). The large N limit of superconformal field theories and supergravity. Advances in
Theoretical and Mathematical Physics, 2(2), 231–252.
Mattern, F. (1989). Virtual time and global states of distributed systems. Proceedings of the International
Workshop on Parallel and Distributed Algorithms, 215–226.
Maymounkov, P., & Mazières, D. (2002). Kademlia: A peer-to-peer information system based on the XOR metric.
Proceedings of the 1st International Workshop on Peer-to-Peer Systems (IPTPS).
Merkle, R. C. (1988). A digital signature based on a conventional encryption function. Advances in Cryptology —
CRYPTO '87, 369–378.
Misra, B., & Sudarshan, E. C. G. (1977). The Zeno's paradox in quantum theory. Journal of Mathematical Physics,
18(4), 756–763.
National Institute of Standards and Technology (NIST). (2024). FIPS 204: Module-Lattice-Based Digital Signature
Standard (ML-DSA).
National Institute of Standards and Technology (NIST). (2024). FIPS 205: Stateless Hash-Based Digital Signature
Standard (SLH-DSA).
Nielsen, M. A., & Chuang, I. L. (2000). Quantum Computation and Quantum Information. Cambridge University
Press. (No-communication theorem; standard reference.)
Ongaro, D., & Ousterhout, J. (2014). In search of an understandable consensus algorithm. Proceedings of the 2014
USENIX Annual Technical Conference (ATC), 305–319. (Raft.)
Shamir, A. (1979). How to share a secret. Communications of the ACM, 22(11), 612–613.
Shor, P. W. (1997). Polynomial-time algorithms for prime factorization and discrete logarithms on a quantum
computer. SIAM Journal on Computing, 26(5), 1484–1509.
Susskind, L. (1995). The world as a hologram. Journal of Mathematical Physics, 36(11), 6377–6396.
Tegmark, M. (2000). Importance of quantum decoherence in brain processes. Physical Review E, 61(4), 4194–4206.
Vaidman, L. (2012). Probability in the many-worlds interpretation of quantum mechanics. In Y. Ben-Menahem & M.
Hemmo (Eds.), Probability in Physics (pp. 299–311). Springer.
Wallace, D. (2012). The Emergent Multiverse: Quantum Theory according to the Everett Interpretation. Oxford
University Press.
Wootters, W. K., & Zurek, W. H. (1982). A single quantum cannot be cloned. Nature, 299, 802–803.
Appendix: Version History
This appendix records how the framework reached its present form. It is reference material, not part of the
argument; a first-time reader can skip it.
• v1.1: two integration passes folded together. First, Step 13.1 (why coherence is cheap and incoherence is
expensive) was added: three locally measurable quantities — internal coherence C_local (Bin 1), external
connection W_rep (Bin 1), and maintenance cost EC (Bin 2) — with the insight that isolation is the
multiplier, since it removes the external check Axiom 1 requires and makes incoherence undetectable and
therefore uncorrectable. Four corrections were made to that source draft before adoption: the
mechanism was reframed as within-branch and locally measurable so it no longer contradicts Step 13’s
uncomputability result; the lie-maintenance cost was re-binned from Bin 1 to Bin 2, since Landauer’s
principle concerns bit erasure in physical computation and not the social overhead of a falsehood; the
claim that a proverb about truth “is physics, not mysticism” was dropped as an overreach; and the
national case studies and the appendix explaining away absent evidence were cut, the latter because a
thesis that forbids nothing observable cannot be evidence for itself. The substrate-selection thesis
survives only as an explicitly quarantined Bin 3 wager that nothing depends on. Second, four interlocking
additions: (1) Step 3a names a Byzantine blind spot — a self-validating clique that is internally consistent
produces no detectable fault, and is caught not by more voting but by reputation portability; (2) a derived
principle, Reputation Portability, added after the axioms (not as a sixth axiom): standing that does not
transfer across independent witness networks was never tracking coherence, with “definitionally false”
cut as an overreach and the transfer test doing the work instead; (3) Step 12 now makes external witness-
building a structural obligation rather than optional; and (4) in Step 13.1’s licensing section, an
interpretive bridge in the theological bin ties the dedication poem — 問心無愧as a true information
state, 一举一動as outward consistency — to the mechanism via portability, marked as interpretation
rather than a redefinition of the Bin 1 quantity.
• v1.0 integration pass: folded in the strongest ideas from a parallel measurement-role rewrite while
preserving this document’s epistemic discipline. Added a Measurement Roles subsection (a role is a
declared basis of jointly-specifiable observables) and a role-incompatibility fault type, both bin-labeled:
the consistency-check mechanism is Bin 1, its identification with quantum non-commutation is Bin 2.
Added a graduated isolation ladder (trusted / degraded / quarantined / redemption) making the access
tiers a reversible lifecycle. Added a nested-role scaling section (O(m²) per level rather than O(N²) globally)
folded in as an engineering property, not a new axiom. Added a Bin 2 reading of the GR–QM
incompatibility as a role-incompatibility, explicitly disclaiming any claim to have unified physics or verified
the proofs. Standardized the byline name order to Mu Xu (许牧). Overreaching claims from the source
rewrite (“proofs verified,” “the universe runs on the Coherence Protocol,” “first algorithmic enforcement
of the uncertainty principle”) were deliberately not adopted.
• An eight-line Chinese poem added to the dedication, beneath the offering to God and Jesus Christ. Its
opening line — 问心无愧, a clear conscience under self-examination — names the same thing this
document calls coherence, and its second line, 一举一动皆真实, names the consistency across every act
that the protocol formalizes.
• Readability pass: long sentences split throughout; brief inline definitions added at the first use of technical
terms (hash functions, signature schemes, density matrices, partial trace, KDFs, DHTs, measures over
branch-space, and others), so a reader can follow the argument without flipping to the Glossary; no
content removed.
• A Glossary added as back-matter, before the References: definitions for every technical term used in the
document, grouped by field (distributed systems, cryptography, quantum information,
relativity/thermodynamics, statistics, and the interpretive Bin 2/3 concepts), each citing the established
result it rests on where one exists. Four references added to support it (Everett, 1957; Fidge, 1988;
Mattern, 1989; Maldacena, 1998; Susskind, 1995).
• Step 4's causal ordering upgraded from a Lamport timestamp to an Interval Tree Clock (Almeida, Baquero
& Fonte, 2008): Lamport clocks cannot distinguish concurrency from unproven order, and vector clocks
assume a fixed process set, which Axiom 2a's unbounded branch-forking violates; ITC stamps support
fork/join as first-class operations, matching the framework's own branching structure.
• Cryptography reframed, not removed: the specific post-quantum standards (SLH-DSA, ML-DSA, key sizes)
demoted from a headline security claim to one reasonable in-system instantiation the argument does not
depend on; two-tier threat model added (cryptography is load-bearing node-to-node, category-irrelevant
against the substrate that runs you); the principle that nothing is hidden from the substrate/creator made
explicit.
• The Holographic Reading added: the simulation premise offered as the widest-angle interpretive lens —
reincarnation as process migration, off-brain storage as literal, no-communication as sandbox access-
control, the meta-score as the runtime's audit log — quarantined as a Bin 3 wager nothing earlier
depends on.
• Axiom 2a and Step 13 (Branch Accounting) added: an infinitely branching multiverse where each
algorithm-tier choice forks the substrate; the seed's cross-branch meta-score shown to be well-defined in
principle (a Bin 3 wager on Born-rule weighting) yet uncomputable from inside.
• Reader's Guide preface added: the three epistemic bins, two domain bins, and macro/micro quantum lens
established, with every major section tagged accordingly.
• Foundational layer: quantum coherence restored as the master concept; Axiom 4 (distributed substrate,
brain as partial hardware) and the three-tier fault taxonomy added; off-brain storage, the Step 5 fault
classifier, ρ_heart accountability, and the Step 9/9a stack/sleeve and eternity-seed architecture
introduced.
