# The Standard Contract Library for Logos - Evice Vision & Roadmap

*Internal doc for the Evice team. Not for the foundation. This is the full long-term vision; the
Warden proposal is the first slice of it. Working umbrella name TBD - candidates: **Bastion /
Keystone / Lodestar**. Warden = the first module (access-control), not the whole library.*

---

## The thesis in one paragraph

Logos has a single-shared-program execution model (SPEL/LEZ) that gives developers low-level
primitives - signer checks, account ownership, PDAs, validity windows - but no standard, audited,
reusable library of the higher-level patterns every serious program needs. On Ethereum that library
is OpenZeppelin. **Logos doesn't have one yet, and it's early enough that the team who builds it
becomes the de-facto standard.** We build it as a modular library - starting with authority
(Warden), with governance, token-extensions, and utilities on the pipeline - built upstream and
foundation-sanctioned, with Evice as the maintainers of the domain.

---

## Why this is the bet (the internal logic)

- **It compounds.** Services don't scale; a library every program imports does. If Logos programs
  build on our modules, every new team becomes a downstream user, and Evice becomes infrastructure
  rather than a contractor. That's the Merkle-Labs outcome, earned through code instead of branding.
- **The timing window is now.** Logos is testnet. The set of teams is small and the standard library
  doesn't exist. Standards get set once per ecosystem, early. We're early.
- **We already own the hardest module.** Authority is the densest gap *and* the area where our
  track record is strongest (LP-0012/0013, RFP-001/002). We start from strength, not from a cold pitch.
- **The foundation is funding this direction.** RFP-001 and RFP-002 (both ours, both accepted) prove
  Logos will fund authority-library work via RFP, and is willing to support development and audits.
  We lean into that: each module is a fundable RFP, audits included.

**Be honest with ourselves about what this is:** an infrastructure-and-positioning play, not a
near-term revenue product. The payoff is Evice becoming the recognized standard-library maintainers
of Logos - which compounds into RFPs, retainers, recognition, and reputation - not license income
from a crate. Frame expectations accordingly.

---

## Design principle: build the gaps, not the natives

The OpenZeppelin analogy is right at the level of *"a modular, audited, reusable library you import
pieces of."* It breaks - usefully - on what to actually build. Roughly half of OZ exists to fill EVM
vacuums that Logos already fills natively. Building those would be wasted effort and would undercut
our credibility. Grounded in the actual SPEL/LEZ source, here's the map:

**Already native - do NOT build:**
- **Tokens (ERC-20/721/1155).** LEZ has one shared **token program** (definition + holding accounts).
  The token standard is the platform's job, not a library import. "ERC-20 for Logos" mostly isn't a thing.
- **SafeMath.** Rust has checked arithmetic; SPEL even has an `Overflow` error variant. Non-issue.
- **Multicall / batching.** `SpelOutput.chained_calls` is native.
- **Basic signature/auth utilities.** Subsumed by the `is_authorized` account model.

**Doesn't map cleanly - threat-model BEFORE touching:**
- **Proxies / upgradeability.** No `delegatecall`/proxy pattern; programs are zkVM binaries keyed by
  program ID. "Upgradeability" really means *"who's authorized to repoint state at a new program ID"* -
  which collapses back into the **authority** module, not a separate proxy library.
- **ReentrancyGuard.** The EVM reentrancy threat model (external call re-entering live mutable storage)
  may not exist in the same form under LEZ's stateless pre/post-state execution. Needs a real
  threat-model analysis before we port a guard that might solve a non-problem. Don't assume.

**Genuine gaps - this is the roadmap (below).**

---

## The module roadmap

### Module 1 - Warden · Access-Control & Authority - **BUILD NOW**

The standard authority layer: `#[require_admin]`, role-based access (`#[require_role]`), two-step
authority rotation (`transfer_admin` / `accept_admin`), freeze/pause guards (`#[require_not_frozen]`),
operator delegation, and caller-program authority (CPI via `caller_program_id`). Differentiator:
**privacy-agnostic authority** - a hidden admin held in a private account, unique to LEZ.

- *Native leverage:* builds on SPEL's signer/owner/`is_authorized`; plugs `lez-multisig` in as an
  authority backend via the chained-call path.
- *Consolidates:* RFP-001 (admin) + RFP-002 (freeze) - our own accepted work becomes its core.
- *Why first:* densest gap, strongest track record, the moat module. Ship it deeply before anything else.

### Module 2 - Governance & Timelock - **pipeline (likely next)**

Token-weighted proposals, voting, quorum, and **delay-then-execute** timelocks. `lez-multisig` covers
N-of-M approval but not weighted voting or time-delayed execution.

- *Native leverage - and this is a real edge:* timelocks map to LEZ's native `block_validity_window` /
  `timestamp_validity_window`. On EVM, OZ had to *build* `TimelockController` to fake delayed execution;
  on Logos the validity-window primitive gets us most of the way for free. Cheaper to build here than
  anywhere else.
- *Depends on:* Warden (governance is "the authority is a governance process").

### Module 3 - Token Extensions - **pipeline (demand-pulled by DeFi)**

The reusable layer on top of the native token program: capped supply, freeze/pause (RFP-002 folds in
here), vesting (the in-flight vesting RFP folds in), snapshots / vote-weight, delegation, allowlist-gated
transfers.

- *Native leverage:* extends the shared token program rather than redefining tokens; freeze reuses
  Warden guards; vesting reuses timelock windows.
- *Demand signal:* our own pipeline (NullPad, Nomos) needs several of these - real pull, not spec work.
- *Watch:* highest first-party-absorption risk - the platform may add some natively. Track before committing.

### Module 4 - Merkle & Attestation Utilities - **pipeline**

Allowlists, airdrop/claim proofs, merkle-verified state, and **attestation / credential primitives**.

- *Note:* this is where the earlier "contributor credential registry" idea returns - correctly, as a
  neutral public-good *utility* (Evice builds rails, the foundation holds issuance keys), not an
  Evice-owned product. It also dovetails with the Logos-Native-Engineer recognition conversation.
- *Native leverage:* storage module for large trees; zk for *private* attestations - squarely our wheelhouse.

### Module 5 - Escrow & Payment Patterns - **pipeline (lower priority)**

Escrow, payment splitter, streaming payments, fee routers. Reusable but more app-level than
infrastructure - lower priority than the layers above.

---

## Sequencing - and the discipline that keeps this alive

**We build one audit-critical module deeply at a time, and let demand pull the next one.** State the
full vision; commit only to authority first.

This is non-negotiable for three honest reasons:
1. **Breadth is how this dies.** OZ earned its catalog over years *after* Ethereum had mass adoption.
   We're on testnet with a small crew. A shallow suite undercuts the "authority-domain owners"
   credibility that doing one thing deeply earns.
2. **Every module is independently audit-critical.** Shipping five half-audited modules multiplies our
   security liability instead of building trust.
3. **First-party risk varies by module.** Authority is sanctioned (RFPs prove it). Token-extensions and
   governance may get partially absorbed by the platform. Depth in authority is the safest moat.

**How we pick module #2:** by *demand*, not by interest. The most-pulled real need on Logos wins -
even if a different module is more fun to build. (Open question below.)

---

## Naming & architecture (open)

Two clean options, decide later:
- **Warden = the whole library**, with authority as its first capability. Simpler brand.
- **Warden = the access-control module** inside a broader library brand (Bastion / Keystone / etc.).
  Scales better as modules grow. Mirrors how "OpenZeppelin Contracts" contains "AccessControl."

Lean toward the second long-term, but don't over-engineer the name before module 1 ships.

---

## Risks (candid, internal)

- **Security liability, per module.** Each module is an ecosystem-wide blast radius if it ships a bug.
  Audit discipline and conservative releases are mandatory, not optional.
- **First-party absorption.** The platform's natural trajectory is to grow the framework. Mitigated by
  building upstream and sanctioned (we *are* the first-party-blessed builders), but real for the
  later modules.
- **Bandwidth.** We already have three live RFP proposals (NullPad, Nomos, Pythia) plus active LP work.
  This is *additional* load. Decide explicitly whether authority is the next big rock or a parallel one -
  parallel is how audit discipline slips.
- **Overlap with our own accepted RFPs.** Warden consolidates Mladen's RFP-001/002. Must be framed -
  with Mladen first - as a continuation he leads, not an absorption.
- **Adoption is gated on foundation blessing.** A "standard" library is only standard if it's recommended
  in the docs/tutorials. That's a foundation decision we have to earn, not assume.

---

## What we'd ask Logos for (per module)

- Dev funding via RFP per module.
- **Audit funding** - non-negotiable for anything recommended for production.
- Recommendation in SPEL docs/tutorials once a module is audited (this is what makes it "standard").
- Agreement on upstream ownership/maintenance relative to SPEL core.

---

## Rough team mapping (to discuss)

- **Bristin** - authority core, event/state primitives, module architecture.
- **Mladen** - authority libraries (RFP-001/002 as Warden's core), audit posture, leads where his
  accepted work is the foundation.
- **Syafiq** - SDK (WASM/C-ABI), tooling/dashboards, the zk / privacy-preserving paths (hidden admin,
  private attestations).

---

## Open questions for the team

1. Umbrella name, and whether Warden is the library or the first module.
2. **Module #2 by demand:** of governance/timelock, token-extensions, and merkle/attestations - which
   have we actually seen teams need on Logos (vs. which is most interesting to build)? The first should win.
3. Authority as the *next* big rock or a *parallel* one, given current pipeline load.
4. Do we pitch Guru the single Warden RFP first, or signal the full library vision up front? (Lean:
   Warden first, vision hinted - earn trust with depth before breadth.)
5. Self-fund vs. RFP-fund module 1.