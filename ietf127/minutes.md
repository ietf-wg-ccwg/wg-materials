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

**Martin Duke:** ICCRG had a presentation on harm, with a 2d plot that showed BBRv3 as bad-ish in some cases (Slide 71 [in this deck](https://datatracker.ietf.org/meeting/127/materials/slides-127-iccrg-improving-the-evaluation-of-heterogenous-congestion-control-algorithm-interactions-00)). Are you planning to address this?

**Neal Cardwell:** We're in touch with the authors and supportive of the work. The charts are probably showing that BBRv2/v3 make bounded efforts to coexist with Reno and CUBIC. To allow Reno and CUBIC to match BBR throughput, we have to avoid causing packet loss for very long periods of time. We'll try to allow Reno to match BBR throughput up to a BDP of about 60 packets or an inter-loss epic of about 2-3 seconds. So BBR should be Reno and CUBIC-friendly for datacenter BDPs and up to 25-30 Mbps, but not larger, that's a known design limitation. I am experimenting with ideas in the lab, but that's a pretty substantial design change, which is probably out of scope of the current draft. My understanding of our intent here is to document the version we have now, knowing that it has these limitations.

**Esteban Carisimo:** We often talk about fairness regarding throughput, but not about regarding buffer bloat, so the deployed algorithms increase latency observed by the users. Yes, maybe it's not fair in terms of throughput, but I wanted to underscore we're making huge progress in terms of latency.

**Reese Enghardt (chair):** I was encouraged to see both the results in ICCRG and the discussion about throughput, as well as discussions about harm metrics for responsiveness. I would love to see this type of research evolve.

**Antonio Vicente:** I found two issues recently, related to startup and extra ack. We can talk more offline, these are not pressing issues. Given the experimental nature of the RFC, we want to continue making progress on this, it can be a good stepping stone for research or drafts on this topic.

**Ian:** I implemented an improvement for startup, but the first version in production didn't do much. So the current draft uses a short window for extra ack. Until I get good production data, I'll stick with what is in the draft.

**Antonio:** The current startup phase of BBR falls behind slow start by a significant amount. There's adjustments to keep up, but they're papering over something else we don't fully understand.

**Neal:** With an initial window of 32 and its current algorithm parameters, it matches traditional CUBIC fairly closely, see [this graph](https://github.com/google/bbr/blob/master/Documentation/startup/gain/analysis/bbr_startup_gain_graph.png).

**Adhitya Philip:** Is there AB testing for the client side, such as device uploads? 
Ian: No. Most of the time, the client doesn't send very much. The only use case I found where I have control over are photo backups and uploads. Android uses a tweaked version of BBRv1 to make it less aggressive, I don't remember the details, but the code is open source.

**Antonio:** Many client side are missing pacing for UDP, it's not widely supported in Mac or Windows, in user space. To implement BBR, you need pacing. Maybe you can have something coarser grained, perhaps another research topic.

**Reese:** We had a few presentations about pacing in ICCRG and we also have [draft-irtf-iccrg-pacing](https://datatracker.ietf.org/doc/draft-irtf-iccrg-pacing/) regarding implementation considerations. Definitely more research is on this topic and on BBR on the client side in ICCRG.

**Apoorv Kothari:** You can implement pacing in software or use the Linux FQ stuff. Do you know if one is better than the other, less or more CPU efficient?

**Ian:** The Linux pacing is actually quite efficient and works quite well. We are not using it in the QUIC implementation because it works better on a client-side connected socket setup where you can set the pacing rate. It makes a lot of sense in an Android environment.

**Chairs:** Let's resolve the open issues, open PRs, and then perhaps move towards Working Group Last Call.

## SCReAMv2

[draft-ietf-ccwg-rfc8298bis-screamv2](https://datatracker.ietf.org/doc/draft-ietf-ccwg-rfc8298bis-screamv2/), presented by Ingemar Johansson (Ericsson) ([slides](https://datatracker.ietf.org/meeting/127/materials/slides-127-ccwg-scream-v2-00))

* Recap from IETF 126 and progress since; draft is now at -03 (fixing publishing issues with -02)
* Designed for low-latency media, keeping a small queue, with 5G cellular access as a target
* New metrics: a latency scaling metric based on queue delay, for better resilience to 5G scheduling jitter
* Removal of the rate policer
* SCReAMv2 in L4S
* SCReAMv2 in WebRTC

**Martin Duke:** In the Google Meet evaluation (slide 6), is GoogleCC Prague-compliant?

**Ingemar Johansson:** No, GoogleCC is not L4S-capable. In this case, the majority of mobile clients don't have L4S enabled, so the comparison does not have L4S at all. But Per has been experimenting with the test network in Sweden. Hopefully L4S should make it better.

* Open issues/topics: cross-traffic detection and remediation, with examples, to avoid SCReAM starving when competing with non-L4S TCP flows

**Chairs:** What's the current state of implementations? There's Google's WebRTC implementations and Ericsson, any I missed?

**Jonathan Lennox:** Yes, I experimented with integrating it into the Jitsi video bridge, not ready yet. It's pretty close to the Google implementation.

**Chairs:** What will be our criteria for deploying?

**Ingemar:** More testing is needed. The WebRTC deployment decision will be up to Google. We don't have our own platforms. We want more people to implement and test, I will personally help where I can.

## Hackathon Updates: QUIC on ns-3

Presented by Mohit P. Tahiliani ([slides](https://datatracker.ietf.org/meeting/127/materials/slides-127-ccwg-ietf-127-hackathon-update-00))

* Many QUIC libraries were interfaced with the ns-3 simulator, including picoquic, neqo, quiche, mvfst, and msquic
* picoquic with and without ns-3: validated running under ns-3 simulated time against Linux network namespace baselines
* Also tested ECN/L4S (picoquic) and ABE (RFC 8511, quiche and picoquic)
* Also a rate-limited sender (msquic)
* Resulted in good experiments and PRs on the underlying QUIC libraries, including a PR to picoquic

**Antonio:** Thank you for this work. Keep it up.

**Mohit P. Tahiliani:** Thanks.

**Alessandro:** Thank you for this work. I think we have a MoQ-related use case as well.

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

**Esteban:** You structured the document as a comparison, I see the value when looking at the details but it was difficult to read the entire flow. How will this coexist with BBR? I'd like to hear more details about the design of the AB test.

**Kazuho Oku:** We might also do BBR, but CUBIC or ACK-driven CCs drive more safer, more mature, and less likely to have harm, which is helpful for the long run.

**Yoshifumi Nishida:** You don't change the behavior in the Reno-friendly region, correct? (Yes.) In your results, does Cuback mostly stay in the Reno-friendly region? For testing, try bigger BDPs and test with ACK compression or ACK aggregation.

**Kazuho:** My understanding is that these benchmarks and the production results above 4 MB are all in the CUBIC region. Regarding ACK batching, all these measurements were with pacing set to all.

**Lars Eggert:** Is this Fastly-only, or should it be used more generally such as in browsers? Do you plan to find academic collaborators? A PhD student could get a really good SIGCOMM paper out of this. As one of the co-authors of the CUBIC RFC, the simplification aspects are very attractive.

**Kazuho:** The production results make me confident. I am not keen on writing papers.

**Antonio:** No CUBIC implementation out there is correct, which worries me. Shall we take a step back and ask what we are accomplishing with congestion controllers? Cubic growth is still slow, should we continue down this road, as it's similar to what already exists? Or should we try to look for faster growth when network conditions change dramatically?

**Kazuho:** I agree. For this comparison, I had to vibe code CUBIC and filed an errata for the CUBIC RFC. This simplification allows us more experiments on ACK-driven controllers.

## Analysis for the Differences Between Standard Congestion Control Schemes

[draft-nishida-ccwg-standard-cc-analysis](https://datatracker.ietf.org/doc/draft-nishida-ccwg-standard-cc-analysis/), presented by Yoshifumi Nishida (Apple) ([slides](https://datatracker.ietf.org/meeting/127/materials/slides-127-ccwg-analysis-for-the-differences-between-standard-congestion-control-schemes-draft-nishida-ccwg-standard-cc-analysis-01))

* Background: differences are undocumented
* Goals and contents
  * Differences between RFC 5681 (TCP), RFC 9002 (QUIC), and RFC 9438 (CUBIC), e.g., initial window, loss window, minimum RTO, slow-start growth, and ssthresh calculation after loss
  * Response to ECN signals
  * Differences between Reno and CUBIC
* Asks the WG whether this analysis could produce a reference document

**Martin Duke:** RFC 9002 for QUIC is different because it incorporates learnings and the changed state of the Internet. I don't think anyone uses Reno in 5681 terms. Documenting these changes is probably not that useful. If there's a desire to clean up the position of the congestion control community into an updated version of something comprehensible, we could either clean up Reno into the current state in a protocol-neutral way, and this update 5681 and 9002, or alternatively do Cuback and not worry about Reno anymore. There's probably space for one of those but not both. I wouldn't mind an RFC along those lines as a proposed standard, but not something like this as a document.

**Yoshifumi:** Do you mean to make TCP Reno obsolete?

**Martin:** If the community thinks we've learned something about Reno and point everyone at the latest version of it, we can do that. I question what real world impact it will have. Students can learn from 5681 or 9002, it doesn't really matter that they're different.

**Guillaume Hetier:** Thank you for putting this together. Just as a document, it was great, I had conversations about different congestion control for TCP and QUIC. I think there's value in documenting why we make those changes.

**Neal:** Agree with Martin. OK to document the rationale for the differences. The QUIC RFC incorporated some of the real-world changes in the Linux TCP implementation. It'll be good to make the IETF documents match reality based on lived experience. Unclear if it's useful to invest time in Reno.

**Rui Paulo:** Agree with most of what was said. A QUIC vs. TCP document is far more important than explaining Reno vs. CUBIC.

**Eric Kinnear (chair):** Interested in the WG's thoughts on what is the real-world impact. If we update things to be protocol-agnostic, would it then make sense to make things consistent?

**Lars Eggert:** In theory, bringing specs into alignment with reality is a good effort. But ideally we'd also align the implementations to the specs.

**Poll:** "CCWG should work on this topic (update Reno and/or CUBIC)"
* Yes: 26, No: 10, No Opinion: 7 (78 present when the poll closed)
* Discussion to continue on the mailing list

**Martin:** I responded No because what would be the positive influence of this document on the Internet?

**Neal:** One positive influence is that QUIC has an approach that's newer and smarter but also more aggressive than the Linux TCP stack. Having the IETF bless these changes could make it easier to get these ideas into Linux.

**Apoorv:** I looked at these details as a reference and then modify them based on measurements in real production systems. It will be useful to correct the reference point, but real production systems will diverge because of their use cases.

**Antonio:** CUBIC is dominant and implementation correctness is difficult, especially in interactions with ratelimited increase. So maybe it's worth doing something, we need at least two things out there that can compete with each other to some extent.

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

**Lars Eggert:** This is very far from adoption, it only has a few simulations. This needs more work, this is not ICCRG. It is not ready for deployment at scale.

**Christian:** We understand the next step is controlled deployment. The AB testing is our version of that.

**Jonathan Lennox:** Would the receive timestamp extension help here?

**Christian:** Yes, we have an early version.

**François Michel:** When those WiFi jitter events happen, it could be because the WiFi chip is doing frequency hopping. I would be interested in studying the comparison between what you're proposing VS not sending through the jitter event but recovering quickly.

**Christian:** We studied that in actual deployments. There are three or four kinds of events in WiFi. Jitter could be due to collision due to hidden nodes, here we get buffered and then delivered alomst immediately.

**Gorry Fairhurst:** What Lars said. It's good to see this deep understanding. We'd love to see data in ICCRG. Adoption here is predicated on many other things.

**Chairs:** Second that, we have talked about stated intent to deploy and using things at scale for how we graduate from incubation to publishing things in CCWG. The union of ICCRG and CCWG brings us a great audience to get us there. So I would encourage you to keep discussing this.

## Action Items

* draft-ietf-ccwg-bbr: authors to resolve remaining issues and open PRs; chairs and authors to prepare for WG Last Call
* Reno/CUBIC update: continue discussion on the mailing list following the poll
