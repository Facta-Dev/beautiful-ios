# Credits

| Source | Methodology | License | Use in this repo |
|---|---|---|---|
| [ei2](https://facta.dev/products/ei2) (`specialist-design` package) | Specialist Design — Design-Role Family Archetype: foundation-first systems design across the design-role specialist family — build the system before judging the screen; audit a design artifact by scoring the disciplines for fit, applying only the 1–3 highest-fit levers, and marking each discipline's signature artifacts Present / Fabricated / Absent with quoted evidence; accessibility is a non-negotiable default and fabricated metrics, research and engagement claims are refused | MIT | [`.claude/agents/client/design-critique-reviewer.md`](.claude/agents/client/design-critique-reviewer.md) |

Facta-Dev customized that methodology — not a text copy: the critique loop
(score-relevance → Present/Fabricated/Absent → recommend the missing highest-fit
 lever), the fabricated red flags and the honest-metrics guardrail are kept;
ei2 plumbing (skill router, slash commands, brand/user-research engagement
disciplines that do not belong to a code-only iOS pack) is dropped; the seven
disciplines are re-anchored to this pack's five design levers — design tokens
in code (D24), the shared component vocabulary in `Core/DesignSystem`,
the shared-status screen contract (§4.3, §6), accessibility built in
(VoiceOver, Dynamic Type, contrast, String Catalogs, §7, §21.1) and
tier-gated delight (Reduce Motion/Transparency, §3.4–§3.5).
