# Projected, Not Fabricated

### An N2P Process-Scaling Study: CORVET/CARMEN and NQPU vs. Cerebras- and NVIDIA-Class Inference Silicon

---

## What This Document Is — and Isn't

This is a transparent, order-of-magnitude **projection exercise**, not a tapeout result. Nothing here has been synthesized, placed-and-routed, or fabricated at TSMC N2P. It answers the question "if these designs' *measured or paper-reported* baselines were scaled forward using TSMC's own publicly disclosed node-to-node improvement figures, what range would that suggest?" — and it is explicit, throughout, about where that question can and can't be answered honestly.

Two ground rules:
1. **Only designs with a real published baseline get scaled.** CARMEN has one (28nm ASIC synthesis results). NQPU does not.
2. **Every projected number is presented as a range, not a point estimate**, and is clearly labeled as illustrative.

If you're looking for a validated number to put in a pitch deck, this isn't it. If you're looking for a methodologically honest first pass at "where could this land," that's what's below.

---

## 1. The Three Designs, Clarified

**CORVET (arXiv:2602.19268, Feb 2026) and CARMEN (arXiv:2605.06878, May 2026) are the same design lineage, not two competitors.** Three of four CORVET authors (Sonu Kumar, Mukul Lokhande, Santosh Kumar Vishvakarma) are also CARMEN authors; CARMEN adds Adam Teman (Bar-Ilan) as a collaborator. Both report the same headline numbers — 4.83 TOPS/mm², 11.67 TOPS/W at 256 PEs, the same Pynq-Z2 validation flow. CARMEN reads as the extended, full-paper version of the same CORDIC-based MAC engine, with deeper SOTA tables and a more complete evaluation. **For the rest of this document, "CARMEN" refers to this single design lineage.**

**NQPU** (the project this repo documents) is a single quantized-MAC primitive plus a single leaky-integrate neuron, demonstrated on a ~$10 Gowin FPGA, with power figures that are self-described as software-projected rather than physically measured. It has never been synthesized as an ASIC, never been built as a PE array, and has no published throughput or efficiency metric in TOPS, TOPS/mm², or TOPS/W — its own unit (nJ/bit on a single accumulator) isn't directly convertible to the metrics the accelerator literature uses.

---

## 2. Real, Measured Baselines (Before Any Projection)

| Metric | CARMEN — 64-PE, 28nm ASIC | CARMEN — 256-PE, 28nm ASIC | NQPU |
|---|---|---|---|
| Precision | FxP-8 | FxP-8 | FxP-8 (MAC stage) / 16-bit accumulator (LIF stage) |
| Area | 0.43 mm² | — (scaled config) | Not synthesized |
| Compute density | — | 4.83 TOPS/mm² | Not measured |
| Energy efficiency | 3.84 TOPS/W | 11.67 TOPS/W | Not measured |
| Per-MAC-stage savings | up to 33% cycle reduction, 21% power reduction vs. prior pipelined CORDIC designs | same | n/a — not a MAC array |
| System-level validation | 154.6 ms / 0.43 W, TinyYOLO-v3 object detection, Pynq-Z2 | same | UART echo loop + golden-model bit-exact matching only |
| Validation basis | ASIC synthesis (Synopsys Design Compiler) + RTL/Vivado FPGA | same | Python software model + low-end FPGA |

This table is the entire reason CARMEN can be projected and NQPU can't yet: **CARMEN has a real number in the units this whole industry measures itself in. NQPU doesn't.**

---

## 3. Methodology for the N2P Projection

We anchor the projection in TSMC's own disclosed comparisons, applied with an explicit "real-world haircut" rather than taken at face value:

- **N3E → N2P (TSMC, direct):** ~18% performance gain, ~36% power reduction, ~20% density gain.
- **28nm → 2nm-class, full generational span (TSMC roadmap, as reported by industry analysts):** ~15× performance-per-watt, ~140× performance-per-watt-per-unit-area.

CARMEN's 28nm baseline is exactly the right starting point for the second figure, so that's the primary anchor. But headline foundry PPA claims are measured on standard-cell test structures and rarely survive intact in a specific design — interconnect doesn't scale as well as logic, memory-bound stages don't benefit from logic density gains, and EDA/PDK maturity at a brand-new node tends to leave gains on the table early on. We apply a **0.5×–1.0× realization factor** to the theoretical multiplier to produce a range instead of a single fake-precise number.

**This is a back-of-envelope method, explicitly.** It does not model actual place-and-route at N2P, doesn't account for CARMEN's specific critical path or memory interface, and isn't a substitute for an actual synthesis run on an N2P PDK (which isn't publicly available to model with anyway — N2P enters volume production in 2H 2026).

---

## 4. CARMEN, Projected to N2P

| Metric | 28nm (measured) | Projected at N2P (range) |
|---|---|---|
| Energy efficiency | 11.67 TOPS/W | **≈ 85–175 TOPS/W** |
| Compute density | 4.83 TOPS/mm² | **≈ 20–45 TOPS/mm²** |

Both figures are **compute-core-only**: no memory subsystem, no I/O, no packaging, no real silicon back from a fab — same scope as the original 28nm numbers, just carried forward by the scaling factors above.

---

## 5. NQPU at N2P: Why This Section Doesn't Have a Number

A single LIF neuron and a single quantized MAC primitive don't have a published TOPS/mm² or TOPS/W to scale — and "TOPS" isn't even the right unit for the integrator stage, which performs shift-adds, not multiply-accumulates. Producing a number here would mean inventing a synthesis result that doesn't exist, then dressing it up with the same methodology used for CARMEN's real data. That would make the two projections look equally credible when they aren't.

**What would actually be needed before this section could be filled in honestly:**
1. Synthesize an actual PE array of the QPU quantized-MAC stage (not just one instance) in a real flow (e.g., Synopsys Design Compiler) at a node where a PDK is available — 28nm is the natural choice for direct comparability with CARMEN.
2. Report real area, power, and throughput from that synthesis — the same units CARMEN reports.
3. *Then* the same 28nm→N2P scaling method used above becomes meaningful, because it would be scaling a real baseline rather than a guess.

Until step 1 happens, any N2P number for NQPU would be fabricated, not projected.

---

## 6. Production-Scale Reference Points (Real, Current, Sourced)

### Cerebras WSE-3 / CS-3 (current shipping chip — WSE-4/CS-4 expected later in 2026, not yet shipping)

| Spec | Value |
|---|---|
| Process | TSMC 5nm |
| Die area | 46,225 mm² (full 300mm wafer) |
| Transistors | 4 trillion |
| AI cores | 900,000 |
| On-chip SRAM | 44 GB at 21 PB/s |
| Peak performance | 125 PFLOPS sparse FP16 / 12.5 PFLOPS dense FP16 |
| System power (CS-3) | ~23 kW |
| → System-level efficiency | ~5.4 TOPS/W (sparse FP16) / ~0.54 TOPS/W (dense FP16) |
| → Die-level compute density | ~2.7 TOPS/mm² (sparse FP16) / ~0.27 TOPS/mm² (dense FP16) |

### NVIDIA B200, NVL72 rack (publicly estimated rack-level figures, not an NVIDIA spec sheet)

| Spec | Value |
|---|---|
| Configuration | 72× B200 GPUs |
| Rack performance | ~360 PFLOPS |
| Rack power | ~132 kW |
| → Rack-level efficiency | ~2.7 TOPS/W |

---

## 7. Why the Obvious Comparison Is Misleading (Read This Before Quoting Any Number)

Stack the numbers and CARMEN's projected 85–175 TOPS/W at N2P looks like it beats Cerebras' real 5.4 TOPS/W by 15–30×. **That comparison is not valid, for four stacked reasons:**

1. **Different abstraction layer.** CARMEN's number is compute-core silicon only — no memory, no I/O, no packaging. Cerebras' number is a complete, shipped, measured system under load: cooling, interconnect, memory, everything included.
2. **Different precision, different workload class.** INT8 fixed-point arithmetic is intrinsically cheaper per operation than FP16 — smaller multipliers, less area and switching activity per op — independent of process node. Comparing raw TOPS/W across precisions without normalizing is a known pitfall in accelerator benchmarking, not a real efficiency advantage.
3. **Different scale of integration.** 900,000 cores and 44GB of on-chip SRAM versus a few hundred PEs on well under 2mm². Real systems pay overheads — memory bandwidth, utilization, control logic, thermal — that a small kernel-level number never has to absorb.
4. **Different validation confidence.** Cerebras' number is real, deployed, measured silicon. CARMEN's projected number is a range derived from a 28nm synthesis estimate scaled by a publicly stated but unvalidated generational multiplier.

The honest takeaway: **most of the gap between "TOPS/W on paper" and "TOPS/W in a shipped product" is the engineering Cerebras has done at system scale — not the process node.** A small, efficient kernel and a complete, deployed accelerator are not interchangeable, no matter what node either one is quoted on.

---

## 8. Honest Summary

| | CORVET/CARMEN | NQPU | Cerebras WSE-3/CS-3 |
|---|---|---|---|
| Validation status | Real 28nm ASIC synthesis + FPGA + system demo | FPGA proof-of-concept, software-estimated power | Real, shipped, measured production system |
| N2P-class projection | Defensible range (85–175 TOPS/W, compute core) | Not possible without a real ASIC baseline first | n/a — already at 5nm in production; would need its own N2-class projection |
| Scale | Single PE array (64–256 PEs) | Single primitive | 900,000 cores, full wafer |
| Fair comparison to Cerebras today? | No — different scope, precision, and validation confidence | No — no comparable baseline exists yet | — |

---

## References

- S. Kumar, M. Lokhande, S. K. Vishvakarma, A. Teman, "CARMEN: CORDIC-Accelerated Resource-Efficient Multi-Precision Inference Engine for Deep Learning," arXiv:2605.06878 [cs.AR], May 2026.
- S. Kumar, M. F. Khan, M. Lokhande, S. K. Vishvakarma, "CORVET: A CORDIC-Powered, Resource-Frugal Mixed-Precision Vector Processing Engine for High-Throughput AIoT Applications," arXiv:2602.19268 [cs.AR], Feb 2026.
- TSMC, "2nm Technology" and "Advanced Logic Technologies for Mobile Devices" — N2P vs. N3E PPA disclosures.
- Tom's Hardware / SemiWiki / SEMIVISION — TSMC N2/N2P roadmap and generational scaling reporting.
- Cerebras Systems, WSE-3 / CS-3 press materials; Introl, "Cerebras Wafer-Scale Engine" technical summary; The Next Platform, WSE-3/WSE-4 reporting.
- NextBigFuture, "Cerebras WSE3 Versus Nvidia B200" — rack-level efficiency estimate (secondary source, not an NVIDIA spec sheet).

---

## About

A methodology-first companion document to the NQPU project: what it would take, and what it doesn't yet take, to talk about these designs on the same axes as production AI silicon.
