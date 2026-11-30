# CCWG Minutes - IETF 127

* Thursday November 19, 2026, 14:00 - 16:00 PST, Continental 4
* Note taker: Altanai Bisht
* Agenda: https://datatracker.ietf.org/doc/agenda-127-ccwg/
* Recording: https://datatracker.ietf.org/meeting/127/session/ccwg

## Chair Slides

[Slides](https://datatracker.ietf.org/meeting/127/materials/slides-127-ccwg-chair-slides-00)

## BBRv3

[draft-ietf-ccwg-bbr](https://datatracker.ietf.org/doc/draft-ietf-ccwg-bbr/), presented by Ian Swett (Google) ([slides](https://datatracker.ietf.org/meeting/127/materials/slides-127-ccwg-bbr-at-ccwg-00))

* Draft is at -07; focus is on refinement and keeping the pseudocode matched to the Linux TCP BBRv3 and Google quiche implementations
* Updates on issues and changes
  * Technical updates to the algorithm: simplified ProbeRTT min_rtt filtering and state handling
  * High loss and loss events in startup
  * Editorial changes
* Status of implementations: Linux TCP BBRv3, Google quiche, and Meta mvfst
* Receiving good feedback

**Martin Duke:** References earlier research on harm measurement and coexistence of BBR with Reno/CUBIC.

**Neal Cardwell:** BBRv2/v3 make bounded efforts to coexist with Reno/CUBIC, but major changes for coexistence at large BDPs are out of scope for the current draft.

**Audience:** Fairness and throughput are well thought through, but not other factors like bufferbloat. Underscores the importance of more metrics.

**Antonio:** Make this a good base for more research. Is pacing missing?

**Ian Swett:** Yes.

**Adhitya:** Is there A/B testing for the client side?

**Ian Swett:** No.

**(Audience):** Pacing on Linux?

**Ian Swett:** Pacing is pretty good in Linux right now.

**Chairs:** Move towards WG Last Call.

## SCReAMv2

[draft-ietf-ccwg-rfc8298bis-screamv2](https://datatracker.ietf.org/doc/draft-ietf-ccwg-rfc8298bis-screamv2/), presented by Ingemar Johansson (Ericsson) ([slides](https://datatracker.ietf.org/meeting/127/materials/slides-127-ccwg-scream-v2-00))

* Recap from IETF 126 and progress since; draft is now at -03 (fixing publishing issues with -02)
* Designed for low-latency media, keeping a small queue, with 5G cellular access as a target
* New metrics: a latency scaling metric based on queue delay, for better resilience to 5G scheduling jitter
* Removal of the rate policer
* SCReAMv2 in L4S
* SCReAMv2 in WebRTC

**Martin Duke:** Is GoogleCC for L4S? And what is the scope of the comparison (Google Meet evaluations)?

**Ingemar Johansson:** No, the comparison is against non-L4S CC.

* Open issues/topics: cross-traffic detection and remediation, with examples, to avoid SCReAM starving when competing with non-L4S TCP flows

**Chairs:** Asked about the current state of implementations at Google and Ericsson.

**Jonathan Lennox:** Yes, Jitsi Videobridge (not ready yet).

## Hackathon Updates: QUIC on ns-3

Presented by Mohit P. Tahiliani ([slides](https://datatracker.ietf.org/meeting/127/materials/slides-127-ccwg-ietf-127-hackathon-update-00))

* Many QUIC libraries were interfaced with the ns-3 simulator, including picoquic, neqo, quiche, mvfst, and msquic
* picoquic with and without ns-3: validated running under ns-3 simulated time against Linux network namespace baselines
* Also tested ECN/L4S (picoquic) and ABE (RFC 8511, quiche and picoquic)
* Also a rate-limited sender (msquic)
* Resulted in good experiments and PRs on the underlying QUIC libraries, including a PR to picoquic

**Antonio:** Keep it up.

**Mohit P. Tahiliani:** Thanks.

**Alessandro:** MoQ-related use case?

**Mohit P. Tahiliani:** Sure.

## Hackathon Updates: L4S Interop

Presented by Greg White (CableLabs) ([slides](https://datatracker.ietf.org/meeting/127/materials/slides-127-ccwg-hackathon-l4s-interop-00))

* Many participating companies collaborated, including Cisco, Netflix, NVIDIA, Jitsi, and Google
* Interop testbed discussion, using emulated bottleneck links with Linux DualPI2 and NetEm
* Accomplishments: 3-party test sharing a single bottleneck between Netflix NDTC, NVIDIA GeForce NOW, and WebRTC with SCReAMv2 in Chrome
* Graphs of overall bottleneck vs. competing CC flows
* WebRTC Pion L4S graphs by Altanai Bisht
* Interop work continues, with upcoming events at CableLabs and at IETF 128

## Network Delivery Time Control (NDTC)

[draft-ageneau-ccwg-ndtc](https://datatracker.ietf.org/doc/draft-ageneau-ccwg-ndtc/), presented by Paul-Louis Ageneau (Netflix) ([slides](https://datatracker.ietf.org/meeting/127/materials/slides-127-ccwg-network-delivery-time-control-update-00))

* Introduction: rate adaptation and congestion control for high-rate, real-time interactive video
* Used in Netflix cloud games
* Fixed issues in -03
* Presented L4S testing results, including interop testing at the Hackathon

**Ingemar Johansson:** Tried on Wi-Fi / cellular networks?

**Paul-Louis Ageneau:** Yes. Performs well over Wi-Fi; slotted cellular links can sometimes lead to suboptimal capacity estimates.

**Vidhi:** TCP or UDP?

**Paul-Louis Ageneau:** UDP, WebRTC.

## CUBACK: CUBIC Driven by the ACK Clock

[draft-kazuho-ccwg-cuback](https://datatracker.ietf.org/doc/draft-kazuho-ccwg-cuback/), presented by Kazuho Oku (Fastly) ([slides](https://datatracker.ietf.org/meeting/127/materials/slides-127-ccwg-cuback-00))

* Algorithm and formulation: a variant of CUBIC driven by the ACK clock rather than wall-clock time
* Differentiators from CUBIC: inverts the CUBIC growth function and unifies it with the Reno-friendly region in a single function, removing wall-clock tracking and the pause/resume logic for application-limited periods
* Work done and work remaining
  * Sensitivity to bandwidth estimates
  * Convergence under ACK clock
  * Reno-friendly estimates
  * Calculation overhead
* Graphs from 5G/LTE/DSL, CUBACK vs. CUBIC
* Production results (Fastly A/B testing)
* Next steps

**Esteban:** This is also complex; check other CCs.

**Kazuho Oku:** Other CCs are helpful for the long run.

**Yoshifumi Nishida:** Try bigger BDPs; test with ACK compression.

**Kazuho Oku:** Measured with pacing.

**Lars Eggert:** Is this Fastly-only, or generally used in browsers? Consider academic venues, like a SIGCOMM paper.

**Kazuho Oku:** Not keen on writing papers.

**Antonio:** No CUBIC implementation out there is correct. What are we accomplishing?

## Analysis for the Differences Between Standard Congestion Control Schemes

[draft-nishida-ccwg-standard-cc-analysis](https://datatracker.ietf.org/doc/draft-nishida-ccwg-standard-cc-analysis/), presented by Yoshifumi Nishida (Apple) ([slides](https://datatracker.ietf.org/meeting/127/materials/slides-127-ccwg-analysis-for-the-differences-between-standard-congestion-control-schemes-draft-nishida-ccwg-standard-cc-analysis-01))

* Background: differences are undocumented
* Goals and contents
  * Differences between RFC 5681 (TCP), RFC 9002 (QUIC), and RFC 9438 (CUBIC), e.g., initial window, loss window, minimum RTO, slow-start growth, and ssthresh calculation after loss
  * Response to ECN signals
  * Differences between Reno and CUBIC
* Asks the WG whether this analysis could produce a reference document

**Martin Duke:** RFC 9002 for QUIC is different because it is based on feedback that came later. Does not want a document.

**Guillaume:** Looks forward to reading it. Wants to know why.

**Neal Cardwell:** OK to document the rationale for the differences.

**Rui Paulo:** A QUIC vs. TCP document is better.

**Lars Eggert:** Update the standard CC instead.

**Apoorv:** Real production systems will diverge because of use cases.

**Antonio:** CUBIC is dominant.

**Poll:** "CCWG should work on this topic (update Reno and/or CUBIC)"
* Yes: 26, No: 10, No Opinion: 7 (78 present when the poll closed)
* Discussion to continue on the mailing list

## C4: Control Without Delay

[draft-huitema-ccwg-c4-spec](https://datatracker.ietf.org/doc/draft-huitema-ccwg-c4-spec/), [draft-huitema-ccwg-c4-design](https://datatracker.ietf.org/doc/draft-huitema-ccwg-c4-design/), [draft-huitema-ccwg-c4-test](https://datatracker.ietf.org/doc/draft-huitema-ccwg-c4-test/), presented by Christian Huitema (Private Octopus Inc.) ([slides](https://datatracker.ietf.org/meeting/127/materials/slides-127-ccwg-c4-control-without-delay-00))

* Graph showing that latency is not constant (e.g., Wi-Fi, 5G, LEO satellites)
* Tracking the data rate (as in BBR)
* Tracking the max RTT
* Tracking decreases in data rate
* Tracking the backlog
* Fairness and sensitivity
* Discussed results of 100 simulations
* Next steps

## Action Items

* draft-ietf-ccwg-bbr: authors to resolve remaining issues and open PRs; chairs and authors to prepare for WG Last Call
* Reno/CUBIC update: continue discussion on the mailing list following the poll
