<!-- GENERATED FILE — do not edit by hand. Run `python scripts/agentindex.py build` (or wait for the daily workflow). -->

# The elimination engine

> There is always a dark horse. A curated list that only ever grows becomes a museum — eventually it recommends tools nobody should install.

When a newer tool **strictly covers** an incumbent, the incumbent is retired into the [graveyard](../README.md#-the-graveyard) with the evidence that retired it.

## The rules

An edge `challenger → incumbent` is recorded only when **all** of the following hold. Each rule exists because dropping it produced a false elimination in testing.

| # | Rule | Threshold | Why |
| ---: | --- | --- | --- |
| 1 | Capability coverage | ≥ 100% | The challenger must do everything the incumbent does. 100% means *everything*. |
| 2 | Popularity | ≥ 1.15× the stars | A strictly better tool nobody uses is not yet a replacement. |
| 3 | Momentum | ≥ 1.00× the star velocity | Stops a stagnant tool from killing a rising one. |
| 4 | Setup cost | no more than +12 friction | A better tool that is much harder to install does not actually replace the old one. |
| 5 | Documentation | challenger within 10 doc points | Prevents replacing a well-documented tool with an undocumented one. |
| 6 | Dominance margin | ≥ 0.55 | Blends the margins so marginal calls stay out of the graveyard. |

A tool is never eliminated by a tool that is itself retired, and a chain (C ⊃ B ⊃ A) keeps only the **strongest direct edge** per incumbent, so the report reads as a decision rather than a transitive closure.

## Lifecycle states

| State | Meaning |
| --- | --- |
| 🟢 Active | Listed normally. |
| 🟡 Dormant | No commits for a long time, but not formally replaced. |
| 🔻 Superseded | Strictly covered by a healthier tool; moved to the graveyard. |
| ⛔ Deprecated | Marked so by a human in `config/overrides.json`. |
| 📦 Archived | The owner archived the repository. |

## Supersede vs. challenger

A pair can be reported without anything being retired. That distinction matters, because the obvious headline example in this space does not actually qualify:

**`magpie` is a challenger to `cc-switch`, not its replacement.** They compete for the same job, and magpie additionally routes other models through the same agent loop. But magpie covers roughly 62% of cc-switch's capability set, and at the time of writing has about 4% of its stars. Recording that as a retirement would mean this list asserting something its own methodology contradicts — so the pair appears under **Challengers**, cc-switch stays listed, and the engine keeps watching. If magpie closes the capability gap and the traction gap, the automatic rules will retire cc-switch on their own.

A curated entry in `config/overrides.json` is therefore a **nomination, not a verdict**: the claim is re-checked against the same coverage rule the automatic engine uses, and recorded as a `supersede` (retire) or a `challenger` (watch) accordingly.

## Recorded eliminations

### AndrewDryga/emisar → getpaseo/paseo

- **Source:** automatic (high confidence)
- **Dominance:** 1.000

Reasons:

- covers 100% of capabilities (5/5)
- 62.71x the stars (29,537 vs 471)
- 529.00x the star velocity (105.8/day vs 0.2/day)
- no harder to set up (24 vs 25 friction)

Evidence:

```json
{
  "incumbent_capabilities": [
    "agent-runtime",
    "cross-agent-support",
    "mcp-support",
    "remote-control",
    "security-isolation"
  ],
  "challenger_capabilities": [
    "agent-runtime",
    "cross-agent-support",
    "gui-desktop",
    "mcp-support",
    "mobile-access",
    "model-routing",
    "multi-agent-orchestration",
    "remote-control",
    "security-isolation",
    "self-hosted",
    "skills-plugins",
    "voice-input",
    "worktree-isolation"
  ],
  "incumbent_health": 52,
  "challenger_health": 85,
  "incumbent_setup_score": 25,
  "challenger_setup_score": 24
}
```

### CopilotKit/OpenBot → affaan-m/ECC

- **Source:** automatic (high confidence)
- **Dominance:** 1.000

Reasons:

- covers 100% of capabilities (10/10)
- 19.34x the stars (332,891 vs 17,212)
- 9.07x the star velocity (573.2/day vs 63.2/day)
- no harder to set up (57 vs 64 friction)

Evidence:

```json
{
  "incumbent_capabilities": [
    "agent-runtime",
    "api-gateway",
    "auto-failover",
    "mcp-support",
    "model-routing",
    "notifications",
    "security-isolation",
    "self-hosted",
    "session-persistence",
    "worktree-isolation"
  ],
  "challenger_capabilities": [
    "agent-runtime",
    "api-gateway",
    "auto-failover",
    "cross-agent-support",
    "gui-desktop",
    "mcp-support",
    "memory-context",
    "model-routing",
    "multi-agent-orchestration",
    "notifications",
    "parallel-execution",
    "security-isolation",
    "self-hosted",
    "session-persistence",
    "skills-plugins",
    "worktree-isolation"
  ],
  "incumbent_health": 73,
  "challenger_health": 89,
  "incumbent_setup_score": 64,
  "challenger_setup_score": 57
}
```

### EliaAlberti/cpr-compress-preserve-resume → farion1231/cc-switch

- **Source:** automatic (high confidence)
- **Dominance:** 1.000

Reasons:

- covers 100% of capabilities (5/5)
- 310.75x the stars (165,631 vs 533)
- 5124.00x the star velocity (256.2/day vs 0.0/day)
- no harder to set up (23 vs 63 friction)

Evidence:

```json
{
  "incumbent_capabilities": [
    "auto-failover",
    "memory-context",
    "session-persistence",
    "skills-plugins",
    "usage-analytics"
  ],
  "challenger_capabilities": [
    "api-gateway",
    "auto-failover",
    "billing-metering",
    "cross-agent-support",
    "gui-desktop",
    "mcp-support",
    "memory-context",
    "model-routing",
    "multi-account-switching",
    "parallel-execution",
    "provider-aggregation",
    "session-persistence",
    "skills-plugins",
    "usage-analytics"
  ],
  "incumbent_health": 39,
  "challenger_health": 94,
  "incumbent_setup_score": 63,
  "challenger_setup_score": 23
}
```

### Ibrahim-3d/orchestrator-supaconductor → iOfficeAI/AionUi

- **Source:** automatic (high confidence)
- **Dominance:** 1.000

Reasons:

- covers 100% of capabilities (5/5)
- 92.14x the stars (35,106 vs 381)
- 256.00x the star velocity (12.8/day vs 0.0/day)
- no harder to set up (2 vs 72 friction)

Evidence:

```json
{
  "incumbent_capabilities": [
    "agent-runtime",
    "cross-agent-support",
    "multi-agent-orchestration",
    "parallel-execution",
    "worktree-isolation"
  ],
  "challenger_capabilities": [
    "agent-runtime",
    "api-gateway",
    "cross-agent-support",
    "gui-desktop",
    "mcp-support",
    "multi-agent-orchestration",
    "notifications",
    "parallel-execution",
    "remote-control",
    "skills-plugins",
    "team-collaboration",
    "worktree-isolation"
  ],
  "incumbent_health": 40,
  "challenger_health": 65,
  "incumbent_setup_score": 72,
  "challenger_setup_score": 2
}
```

### IvanMurzak/Godot-MCP → langfuse/langfuse

- **Source:** automatic (high confidence)
- **Dominance:** 1.000

Reasons:

- covers 100% of capabilities (4/4)
- 81.31x the stars (39,274 vs 483)
- 12.71x the star velocity (35.6/day vs 2.8/day)
- no harder to set up (24 vs 37 friction)

Evidence:

```json
{
  "incumbent_capabilities": [
    "cross-agent-support",
    "mcp-support",
    "self-hosted",
    "skills-plugins"
  ],
  "challenger_capabilities": [
    "agent-runtime",
    "cross-agent-support",
    "gui-desktop",
    "mcp-support",
    "model-routing",
    "multi-agent-orchestration",
    "self-hosted",
    "skills-plugins",
    "usage-analytics"
  ],
  "incumbent_health": 53,
  "challenger_health": 76,
  "incumbent_setup_score": 37,
  "challenger_setup_score": 24
}
```

### Lampese/codex-switcher → WhiteBr1ck/agy-powertools

- **Source:** automatic (high confidence)
- **Dominance:** 1.000

Reasons:

- covers 100% of capabilities (6/6)
- 7.48x the stars (7,615 vs 1,018)
- 10.06x the star velocity (32.2/day vs 3.2/day)
- no harder to set up (24 vs 42 friction)

Evidence:

```json
{
  "incumbent_capabilities": [
    "auto-failover",
    "cross-agent-support",
    "gui-desktop",
    "multi-account-switching",
    "multi-agent-orchestration",
    "quota-management"
  ],
  "challenger_capabilities": [
    "agent-runtime",
    "auto-failover",
    "billing-metering",
    "cross-agent-support",
    "gui-desktop",
    "mcp-support",
    "model-routing",
    "multi-account-switching",
    "multi-agent-orchestration",
    "notifications",
    "quota-distribution",
    "quota-management",
    "remote-control",
    "security-isolation",
    "usage-analytics",
    "worktree-isolation"
  ],
  "incumbent_health": 51,
  "challenger_health": 69,
  "incumbent_setup_score": 42,
  "challenger_setup_score": 24
}
```

### golutra/golutra → NousResearch/hermes-agent

- **Source:** automatic (high confidence)
- **Dominance:** 1.000

Reasons:

- covers 100% of capabilities (9/9)
- 71.49x the stars (278,671 vs 3,898)
- 528.00x the star velocity (422.4/day vs 0.8/day)
- no harder to set up (15 vs 22 friction)

Evidence:

```json
{
  "incumbent_capabilities": [
    "cross-agent-support",
    "gui-desktop",
    "mcp-support",
    "memory-context",
    "mobile-access",
    "multi-agent-orchestration",
    "parallel-execution",
    "remote-control",
    "session-persistence"
  ],
  "challenger_capabilities": [
    "cross-agent-support",
    "gui-desktop",
    "mcp-support",
    "memory-context",
    "mobile-access",
    "model-routing",
    "multi-agent-orchestration",
    "parallel-execution",
    "remote-control",
    "session-persistence",
    "skills-plugins"
  ],
  "incumbent_health": 54,
  "challenger_health": 93,
  "incumbent_setup_score": 22,
  "challenger_setup_score": 15
}
```

### google/artemis → msitarzewski/agency-agents

- **Source:** automatic (high confidence)
- **Dominance:** 1.000

Reasons:

- covers 100% of capabilities (6/6)
- 8.98x the stars (179,390 vs 19,968)
- 6.81x the star velocity (216.6/day vs 31.8/day)
- no harder to set up (1 vs 56 friction)

Evidence:

```json
{
  "incumbent_capabilities": [
    "auto-failover",
    "cross-agent-support",
    "mcp-support",
    "mobile-access",
    "multi-agent-orchestration",
    "notifications"
  ],
  "challenger_capabilities": [
    "agent-runtime",
    "api-gateway",
    "auto-failover",
    "billing-metering",
    "cross-agent-support",
    "gui-desktop",
    "mcp-support",
    "memory-context",
    "mobile-access",
    "multi-account-switching",
    "multi-agent-orchestration",
    "notifications",
    "parallel-execution",
    "security-isolation",
    "skills-plugins",
    "team-collaboration",
    "voice-input"
  ],
  "incumbent_health": 58,
  "challenger_health": 98,
  "incumbent_setup_score": 56,
  "challenger_setup_score": 1
}
```

### jacobaraujo7/remote_pi → getpaseo/paseo

- **Source:** automatic (high confidence)
- **Dominance:** 1.000

Reasons:

- covers 100% of capabilities (5/5)
- 55.11x the stars (29,537 vs 536)
- 264.50x the star velocity (105.8/day vs 0.4/day)
- no harder to set up (24 vs 36 friction)

Evidence:

```json
{
  "incumbent_capabilities": [
    "agent-runtime",
    "mobile-access",
    "multi-agent-orchestration",
    "remote-control",
    "self-hosted"
  ],
  "challenger_capabilities": [
    "agent-runtime",
    "cross-agent-support",
    "gui-desktop",
    "mcp-support",
    "mobile-access",
    "model-routing",
    "multi-agent-orchestration",
    "remote-control",
    "security-isolation",
    "self-hosted",
    "skills-plugins",
    "voice-input",
    "worktree-isolation"
  ],
  "incumbent_health": 50,
  "challenger_health": 85,
  "incumbent_setup_score": 36,
  "challenger_setup_score": 24
}
```

### josstei/maestro-orchestrate → microsoft/TokenEconomizer

- **Source:** automatic (high confidence)
- **Dominance:** 1.000

Reasons:

- covers 100% of capabilities (4/4)
- 19.77x the stars (9,825 vs 497)
- 48.50x the star velocity (19.4/day vs 0.4/day)
- no harder to set up (36 vs 51 friction)

Evidence:

```json
{
  "incumbent_capabilities": [
    "cross-agent-support",
    "mcp-support",
    "multi-agent-orchestration",
    "session-persistence"
  ],
  "challenger_capabilities": [
    "agent-runtime",
    "cross-agent-support",
    "gui-desktop",
    "mcp-support",
    "multi-agent-orchestration",
    "notifications",
    "security-isolation",
    "session-persistence"
  ],
  "incumbent_health": 46,
  "challenger_health": 64,
  "incumbent_setup_score": 51,
  "challenger_setup_score": 36
}
```

### jtydhr88/comfyui-custom-node-skills → data-goblin/power-bi-agentic-development

- **Source:** automatic (high confidence)
- **Dominance:** 1.000

Reasons:

- covers 100% of capabilities (4/4)
- 3.48x the stars (1,147 vs 330)
- 12.00x the star velocity (0.6/day vs 0.0/day)
- no harder to set up (34 vs 50 friction)

Evidence:

```json
{
  "incumbent_capabilities": [
    "cross-agent-support",
    "gui-desktop",
    "multi-agent-orchestration",
    "skills-plugins"
  ],
  "challenger_capabilities": [
    "agent-runtime",
    "auto-failover",
    "cross-agent-support",
    "gui-desktop",
    "mcp-support",
    "multi-agent-orchestration",
    "skills-plugins"
  ],
  "incumbent_health": 45,
  "challenger_health": 57,
  "incumbent_setup_score": 50,
  "challenger_setup_score": 34
}
```

### kagisearch/kagimcp → langfuse/langfuse

- **Source:** automatic (high confidence)
- **Dominance:** 1.000

Reasons:

- covers 100% of capabilities (4/4)
- 66.45x the stars (39,274 vs 591)
- 89.00x the star velocity (35.6/day vs 0.4/day)
- no harder to set up (24 vs 46 friction)

Evidence:

```json
{
  "incumbent_capabilities": [
    "cross-agent-support",
    "mcp-support",
    "model-routing",
    "self-hosted"
  ],
  "challenger_capabilities": [
    "agent-runtime",
    "cross-agent-support",
    "gui-desktop",
    "mcp-support",
    "model-routing",
    "multi-agent-orchestration",
    "self-hosted",
    "skills-plugins",
    "usage-analytics"
  ],
  "incumbent_health": 46,
  "challenger_health": 76,
  "incumbent_setup_score": 46,
  "challenger_setup_score": 24
}
```

### lili-luo/aicoding-cookbook → openfilm/openfilm

- **Source:** automatic (high confidence)
- **Dominance:** 1.000

Reasons:

- covers 100% of capabilities (5/5)
- 19.18x the stars (12,927 vs 674)
- 166.45x the star velocity (304.6/day vs 1.8/day)
- no harder to set up (9 vs 29 friction)

Evidence:

```json
{
  "incumbent_capabilities": [
    "agent-runtime",
    "cross-agent-support",
    "gui-desktop",
    "mcp-support",
    "skills-plugins"
  ],
  "challenger_capabilities": [
    "agent-runtime",
    "cross-agent-support",
    "gui-desktop",
    "mcp-support",
    "skills-plugins"
  ],
  "incumbent_health": 53,
  "challenger_health": 87,
  "incumbent_setup_score": 29,
  "challenger_setup_score": 9
}
```

### linxidnju/OpenTag → getpaseo/paseo

- **Source:** automatic (high confidence)
- **Dominance:** 1.000

Reasons:

- covers 100% of capabilities (4/4)
- 65.78x the stars (29,537 vs 449)
- 2116.00x the star velocity (105.8/day vs 0.0/day)
- no harder to set up (24 vs 45 friction)

Evidence:

```json
{
  "incumbent_capabilities": [
    "agent-runtime",
    "cross-agent-support",
    "mcp-support",
    "security-isolation"
  ],
  "challenger_capabilities": [
    "agent-runtime",
    "cross-agent-support",
    "gui-desktop",
    "mcp-support",
    "mobile-access",
    "model-routing",
    "multi-agent-orchestration",
    "remote-control",
    "security-isolation",
    "self-hosted",
    "skills-plugins",
    "voice-input",
    "worktree-isolation"
  ],
  "incumbent_health": 41,
  "challenger_health": 85,
  "incumbent_setup_score": 45,
  "challenger_setup_score": 24
}
```

### matrixorigin/memoria → affaan-m/ECC

- **Source:** automatic (high confidence)
- **Dominance:** 1.000

Reasons:

- covers 100% of capabilities (6/6)
- 520.14x the stars (332,891 vs 640)
- 573.20x the star velocity (573.2/day vs 1.0/day)
- no harder to set up (57 vs 63 friction)

Evidence:

```json
{
  "incumbent_capabilities": [
    "cross-agent-support",
    "mcp-support",
    "memory-context",
    "security-isolation",
    "self-hosted",
    "worktree-isolation"
  ],
  "challenger_capabilities": [
    "agent-runtime",
    "api-gateway",
    "auto-failover",
    "cross-agent-support",
    "gui-desktop",
    "mcp-support",
    "memory-context",
    "model-routing",
    "multi-agent-orchestration",
    "notifications",
    "parallel-execution",
    "security-isolation",
    "self-hosted",
    "session-persistence",
    "skills-plugins",
    "worktree-isolation"
  ],
  "incumbent_health": 51,
  "challenger_health": 89,
  "incumbent_setup_score": 63,
  "challenger_setup_score": 57
}
```

### microsoft/power-platform-skills → getpaseo/paseo

- **Source:** automatic (high confidence)
- **Dominance:** 1.000

Reasons:

- covers 100% of capabilities (7/7)
- 23.09x the stars (29,537 vs 1,279)
- 40.69x the star velocity (105.8/day vs 2.6/day)
- no harder to set up (24 vs 29 friction)

Evidence:

```json
{
  "incumbent_capabilities": [
    "cross-agent-support",
    "gui-desktop",
    "mcp-support",
    "mobile-access",
    "security-isolation",
    "skills-plugins",
    "worktree-isolation"
  ],
  "challenger_capabilities": [
    "agent-runtime",
    "cross-agent-support",
    "gui-desktop",
    "mcp-support",
    "mobile-access",
    "model-routing",
    "multi-agent-orchestration",
    "remote-control",
    "security-isolation",
    "self-hosted",
    "skills-plugins",
    "voice-input",
    "worktree-isolation"
  ],
  "incumbent_health": 53,
  "challenger_health": 85,
  "incumbent_setup_score": 29,
  "challenger_setup_score": 24
}
```

### mirabase/mirabase → affaan-m/ECC

- **Source:** automatic (high confidence)
- **Dominance:** 1.000

Reasons:

- covers 100% of capabilities (12/12)
- 147.30x the stars (332,891 vs 2,260)
- 5.77x the star velocity (573.2/day vs 99.4/day)
- no harder to set up (57 vs 57 friction)

Evidence:

```json
{
  "incumbent_capabilities": [
    "agent-runtime",
    "api-gateway",
    "cross-agent-support",
    "mcp-support",
    "memory-context",
    "model-routing",
    "multi-agent-orchestration",
    "notifications",
    "parallel-execution",
    "self-hosted",
    "skills-plugins",
    "worktree-isolation"
  ],
  "challenger_capabilities": [
    "agent-runtime",
    "api-gateway",
    "auto-failover",
    "cross-agent-support",
    "gui-desktop",
    "mcp-support",
    "memory-context",
    "model-routing",
    "multi-agent-orchestration",
    "notifications",
    "parallel-execution",
    "security-isolation",
    "self-hosted",
    "session-persistence",
    "skills-plugins",
    "worktree-isolation"
  ],
  "incumbent_health": 77,
  "challenger_health": 89,
  "incumbent_setup_score": 57,
  "challenger_setup_score": 57
}
```

### rsmdt/the-startup → NousResearch/hermes-agent

- **Source:** automatic (high confidence)
- **Dominance:** 1.000

Reasons:

- covers 100% of capabilities (4/4)
- 473.13x the stars (278,671 vs 589)
- 8448.00x the star velocity (422.4/day vs 0.0/day)
- no harder to set up (15 vs 25 friction)

Evidence:

```json
{
  "incumbent_capabilities": [
    "memory-context",
    "multi-agent-orchestration",
    "parallel-execution",
    "skills-plugins"
  ],
  "challenger_capabilities": [
    "cross-agent-support",
    "gui-desktop",
    "mcp-support",
    "memory-context",
    "mobile-access",
    "model-routing",
    "multi-agent-orchestration",
    "parallel-execution",
    "remote-control",
    "session-persistence",
    "skills-plugins"
  ],
  "incumbent_health": 51,
  "challenger_health": 93,
  "incumbent_setup_score": 25,
  "challenger_setup_score": 15
}
```

### savannahfeder/agentbox → callstack/agent-device

- **Source:** automatic (high confidence)
- **Dominance:** 1.000

Reasons:

- covers 100% of capabilities (8/8)
- 11.83x the stars (5,963 vs 504)
- 28.00x the star velocity (11.2/day vs 0.4/day)
- no harder to set up (24 vs 27 friction)

Evidence:

```json
{
  "incumbent_capabilities": [
    "agent-runtime",
    "cross-agent-support",
    "gui-desktop",
    "mcp-support",
    "mobile-access",
    "parallel-execution",
    "remote-control",
    "worktree-isolation"
  ],
  "challenger_capabilities": [
    "agent-runtime",
    "cross-agent-support",
    "gui-desktop",
    "mcp-support",
    "mobile-access",
    "multi-agent-orchestration",
    "parallel-execution",
    "remote-control",
    "worktree-isolation"
  ],
  "incumbent_health": 50,
  "challenger_health": 65,
  "incumbent_setup_score": 27,
  "challenger_setup_score": 24
}
```

### basketikun/chatgpt2api → decolua/9router

- **Source:** automatic (medium confidence)
- **Dominance:** 0.995

Reasons:

- covers 100% of capabilities (4/4)
- 4.67x the stars (33,842 vs 7,254)
- 5.20x the star velocity (26.0/day vs 5.0/day)
- slightly heavier setup (+1 friction, within tolerance)

Evidence:

```json
{
  "incumbent_capabilities": [
    "billing-metering",
    "multi-account-switching",
    "quota-management",
    "self-hosted"
  ],
  "challenger_capabilities": [
    "api-gateway",
    "billing-metering",
    "cross-agent-support",
    "model-routing",
    "multi-account-switching",
    "quota-management",
    "remote-control",
    "self-hosted",
    "usage-analytics"
  ],
  "incumbent_health": 52,
  "challenger_health": 65,
  "incumbent_setup_score": 72,
  "challenger_setup_score": 73
}
```

### deusyu/translate-book → NousResearch/hermes-agent

- **Source:** automatic (high confidence)
- **Dominance:** 0.988

Reasons:

- covers 100% of capabilities (4/4)
- 89.81x the stars (278,671 vs 3,103)
- 4.52x the star velocity (422.4/day vs 93.4/day)
- no harder to set up (15 vs 16 friction)

Evidence:

```json
{
  "incumbent_capabilities": [
    "cross-agent-support",
    "multi-agent-orchestration",
    "parallel-execution",
    "skills-plugins"
  ],
  "challenger_capabilities": [
    "cross-agent-support",
    "gui-desktop",
    "mcp-support",
    "memory-context",
    "mobile-access",
    "model-routing",
    "multi-agent-orchestration",
    "parallel-execution",
    "remote-control",
    "session-persistence",
    "skills-plugins"
  ],
  "incumbent_health": 79,
  "challenger_health": 93,
  "incumbent_setup_score": 16,
  "challenger_setup_score": 15
}
```

### MemTensor/memmy-agent → akitaonrails/ai-memory

- **Source:** automatic (medium confidence)
- **Dominance:** 0.980

Reasons:

- covers 100% of capabilities (7/7)
- 7.19x the stars (17,498 vs 2,434)
- 12.45x the star velocity (27.4/day vs 2.2/day)
- slightly heavier setup (+4 friction, within tolerance)

Evidence:

```json
{
  "incumbent_capabilities": [
    "agent-runtime",
    "cross-agent-support",
    "gui-desktop",
    "mcp-support",
    "memory-context",
    "model-routing",
    "team-collaboration"
  ],
  "challenger_capabilities": [
    "agent-runtime",
    "api-gateway",
    "cross-agent-support",
    "gui-desktop",
    "mcp-support",
    "memory-context",
    "model-routing",
    "security-isolation",
    "skills-plugins",
    "team-collaboration",
    "worktree-isolation"
  ],
  "incumbent_health": 57,
  "challenger_health": 67,
  "incumbent_setup_score": 42,
  "challenger_setup_score": 46
}
```

### johannesjo/parallel-code → leepokai/Codync

- **Source:** automatic (high confidence)
- **Dominance:** 0.977

Reasons:

- covers 100% of capabilities (7/7)
- 2.71x the stars (3,103 vs 1,146)
- 70.75x the star velocity (56.6/day vs 0.8/day)
- no harder to set up (9 vs 24 friction)

Evidence:

```json
{
  "incumbent_capabilities": [
    "agent-runtime",
    "cross-agent-support",
    "gui-desktop",
    "mobile-access",
    "notifications",
    "remote-control",
    "worktree-isolation"
  ],
  "challenger_capabilities": [
    "agent-runtime",
    "cross-agent-support",
    "gui-desktop",
    "mcp-support",
    "mobile-access",
    "multi-agent-orchestration",
    "notifications",
    "parallel-execution",
    "remote-control",
    "security-isolation",
    "usage-analytics",
    "worktree-isolation"
  ],
  "incumbent_health": 56,
  "challenger_health": 72,
  "incumbent_setup_score": 24,
  "challenger_setup_score": 9
}
```

### 0xK3vin/MegaMemory → Gentleman-Programming/engram

- **Source:** automatic (medium confidence)
- **Dominance:** 0.970

Reasons:

- covers 100% of capabilities (5/5)
- 9.12x the stars (8,783 vs 963)
- 41.00x the star velocity (16.4/day vs 0.4/day)
- slightly heavier setup (+6 friction, within tolerance)

Evidence:

```json
{
  "incumbent_capabilities": [
    "agent-runtime",
    "cross-agent-support",
    "mcp-support",
    "memory-context",
    "session-persistence"
  ],
  "challenger_capabilities": [
    "agent-runtime",
    "cross-agent-support",
    "mcp-support",
    "memory-context",
    "session-persistence"
  ],
  "incumbent_health": 52,
  "challenger_health": 63,
  "incumbent_setup_score": 28,
  "challenger_setup_score": 34
}
```

### breferrari/obsidian-mind → DeusData/codebase-memory-mcp

- **Source:** automatic (medium confidence)
- **Dominance:** 0.970

Reasons:

- covers 100% of capabilities (7/7)
- 8.95x the stars (50,533 vs 5,644)
- 14.33x the star velocity (25.8/day vs 1.8/day)
- slightly heavier setup (+6 friction, within tolerance)

Evidence:

```json
{
  "incumbent_capabilities": [
    "agent-runtime",
    "auto-failover",
    "cross-agent-support",
    "mcp-support",
    "memory-context",
    "multi-agent-orchestration",
    "skills-plugins"
  ],
  "challenger_capabilities": [
    "agent-runtime",
    "auto-failover",
    "cross-agent-support",
    "mcp-support",
    "memory-context",
    "multi-account-switching",
    "multi-agent-orchestration",
    "self-hosted",
    "skills-plugins",
    "worktree-isolation"
  ],
  "incumbent_health": 58,
  "challenger_health": 68,
  "incumbent_setup_score": 58,
  "challenger_setup_score": 64
}
```

### zilliztech/memsearch → HKUDS/DeepTutor

- **Source:** automatic (medium confidence)
- **Dominance:** 0.970

Reasons:

- covers 100% of capabilities (7/7)
- 22.36x the stars (70,221 vs 3,141)
- 32.96x the star velocity (164.8/day vs 5.0/day)
- slightly heavier setup (+6 friction, within tolerance)

Evidence:

```json
{
  "incumbent_capabilities": [
    "agent-runtime",
    "cross-agent-support",
    "memory-context",
    "model-routing",
    "self-hosted",
    "skills-plugins",
    "team-collaboration"
  ],
  "challenger_capabilities": [
    "agent-runtime",
    "auto-failover",
    "billing-metering",
    "cross-agent-support",
    "mcp-support",
    "memory-context",
    "model-routing",
    "multi-account-switching",
    "multi-agent-orchestration",
    "security-isolation",
    "self-hosted",
    "session-persistence",
    "skills-plugins",
    "team-collaboration"
  ],
  "incumbent_health": 57,
  "challenger_health": 88,
  "incumbent_setup_score": 55,
  "challenger_setup_score": 61
}
```

### vibeeval/vibecosystem → huytieu/COG-second-brain

- **Source:** automatic (medium confidence)
- **Dominance:** 0.966

Reasons:

- covers 100% of capabilities (5/5)
- 2.95x the stars (1,635 vs 554)
- 48.00x the star velocity (2.4/day vs 0.0/day)
- slightly heavier setup (+6 friction, within tolerance)

Evidence:

```json
{
  "incumbent_capabilities": [
    "cross-agent-support",
    "mcp-support",
    "memory-context",
    "multi-agent-orchestration",
    "skills-plugins"
  ],
  "challenger_capabilities": [
    "agent-runtime",
    "cross-agent-support",
    "gui-desktop",
    "mcp-support",
    "memory-context",
    "model-routing",
    "multi-agent-orchestration",
    "skills-plugins",
    "team-collaboration"
  ],
  "incumbent_health": 49,
  "challenger_health": 57,
  "incumbent_setup_score": 37,
  "challenger_setup_score": 43
}
```

### ndycode/codex-multi-auth → nejib1/Free-LLM

- **Source:** automatic (high confidence)
- **Dominance:** 0.966

Reasons:

- covers 100% of capabilities (7/7)
- 2.58x the stars (1,528 vs 592)
- 14.25x the star velocity (11.4/day vs 0.8/day)
- no harder to set up (30 vs 41 friction)

Evidence:

```json
{
  "incumbent_capabilities": [
    "api-gateway",
    "auto-failover",
    "cross-agent-support",
    "gui-desktop",
    "multi-account-switching",
    "quota-management",
    "voice-input"
  ],
  "challenger_capabilities": [
    "agent-runtime",
    "api-gateway",
    "auto-failover",
    "billing-metering",
    "cross-agent-support",
    "gui-desktop",
    "mcp-support",
    "model-routing",
    "multi-account-switching",
    "notifications",
    "quota-management",
    "self-hosted",
    "skills-plugins",
    "voice-input"
  ],
  "incumbent_health": 54,
  "challenger_health": 61,
  "incumbent_setup_score": 41,
  "challenger_setup_score": 30
}
```

### LodyAI/Lody → getpaseo/paseo

- **Source:** automatic (medium confidence)
- **Dominance:** 0.923

Reasons:

- covers 100% of capabilities (8/8)
- 12.63x the stars (29,537 vs 2,339)
- 4.37x the star velocity (105.8/day vs 24.2/day)
- slightly heavier setup (+12 friction, within tolerance)

Evidence:

```json
{
  "incumbent_capabilities": [
    "agent-runtime",
    "cross-agent-support",
    "mcp-support",
    "mobile-access",
    "multi-agent-orchestration",
    "remote-control",
    "self-hosted",
    "worktree-isolation"
  ],
  "challenger_capabilities": [
    "agent-runtime",
    "cross-agent-support",
    "gui-desktop",
    "mcp-support",
    "mobile-access",
    "model-routing",
    "multi-agent-orchestration",
    "remote-control",
    "security-isolation",
    "self-hosted",
    "skills-plugins",
    "voice-input",
    "worktree-isolation"
  ],
  "incumbent_health": 62,
  "challenger_health": 85,
  "incumbent_setup_score": 12,
  "challenger_setup_score": 24
}
```

### SethGammon/Citadel → pedrohcgs/claude-code-my-workflow

- **Source:** automatic (high confidence)
- **Dominance:** 0.900

Reasons:

- covers 100% of capabilities (4/4)
- 1.93x the stars (1,831 vs 947)
- 60.00x the star velocity (3.0/day vs 0.0/day)
- no harder to set up (8 vs 30 friction)

Evidence:

```json
{
  "incumbent_capabilities": [
    "cross-agent-support",
    "gui-desktop",
    "skills-plugins",
    "worktree-isolation"
  ],
  "challenger_capabilities": [
    "cross-agent-support",
    "gui-desktop",
    "mcp-support",
    "memory-context",
    "model-routing",
    "multi-agent-orchestration",
    "parallel-execution",
    "security-isolation",
    "skills-plugins",
    "worktree-isolation"
  ],
  "incumbent_health": 54,
  "challenger_health": 58,
  "incumbent_setup_score": 30,
  "challenger_setup_score": 8
}
```

### saadkamal/opensky → walidboulanouar/freefall

- **Source:** automatic (medium confidence)
- **Dominance:** 0.890

Reasons:

- covers 100% of capabilities (4/4)
- 4.75x the stars (48,529 vs 10,227)
- 2.96x the star velocity (717.0/day vs 242.4/day)
- slightly heavier setup (+9 friction, within tolerance)

Evidence:

```json
{
  "incumbent_capabilities": [
    "gui-desktop",
    "model-routing",
    "self-hosted",
    "voice-input"
  ],
  "challenger_capabilities": [
    "agent-runtime",
    "api-gateway",
    "auto-failover",
    "cross-agent-support",
    "gui-desktop",
    "mcp-support",
    "model-routing",
    "self-hosted",
    "skills-plugins",
    "voice-input"
  ],
  "incumbent_health": 87,
  "challenger_health": 89,
  "incumbent_setup_score": 30,
  "challenger_setup_score": 39
}
```

### RooAGI/Membrick → huytieu/COG-second-brain

- **Source:** automatic (medium confidence)
- **Dominance:** 0.854

Reasons:

- covers 100% of capabilities (4/4)
- 2.71x the stars (1,635 vs 603)
- 3.00x the star velocity (2.4/day vs 0.8/day)
- slightly heavier setup (+12 friction, within tolerance)

Evidence:

```json
{
  "incumbent_capabilities": [
    "agent-runtime",
    "cross-agent-support",
    "mcp-support",
    "memory-context"
  ],
  "challenger_capabilities": [
    "agent-runtime",
    "cross-agent-support",
    "gui-desktop",
    "mcp-support",
    "memory-context",
    "model-routing",
    "multi-agent-orchestration",
    "skills-plugins",
    "team-collaboration"
  ],
  "incumbent_health": 53,
  "challenger_health": 57,
  "incumbent_setup_score": 31,
  "challenger_setup_score": 43
}
```

### GizClaw/flowcraft → tigicion/dao-code

- **Source:** automatic (medium confidence)
- **Dominance:** 0.830

Reasons:

- covers 100% of capabilities (5/5)
- 1.62x the stars (606 vs 374)
- 14.65x the star velocity (2.9/day vs 0.2/day)
- slightly heavier setup (+6 friction, within tolerance)

Evidence:

```json
{
  "incumbent_capabilities": [
    "cross-agent-support",
    "mcp-support",
    "memory-context",
    "skills-plugins",
    "worktree-isolation"
  ],
  "challenger_capabilities": [
    "agent-runtime",
    "cross-agent-support",
    "gui-desktop",
    "mcp-support",
    "memory-context",
    "multi-account-switching",
    "multi-agent-orchestration",
    "skills-plugins",
    "usage-analytics",
    "worktree-isolation"
  ],
  "incumbent_health": 52,
  "challenger_health": 53,
  "incumbent_setup_score": 28,
  "challenger_setup_score": 34
}
```

### okf-memory/okf-agent-memory → huytieu/COG-second-brain

- **Source:** automatic (high confidence)
- **Dominance:** 0.819

Reasons:

- covers 100% of capabilities (5/5)
- 1.79x the stars (1,635 vs 913)
- 3.00x the star velocity (2.4/day vs 0.8/day)
- no harder to set up (43 vs 45 friction)

Evidence:

```json
{
  "incumbent_capabilities": [
    "agent-runtime",
    "cross-agent-support",
    "mcp-support",
    "memory-context",
    "multi-agent-orchestration"
  ],
  "challenger_capabilities": [
    "agent-runtime",
    "cross-agent-support",
    "gui-desktop",
    "mcp-support",
    "memory-context",
    "model-routing",
    "multi-agent-orchestration",
    "skills-plugins",
    "team-collaboration"
  ],
  "incumbent_health": 53,
  "challenger_health": 57,
  "incumbent_setup_score": 45,
  "challenger_setup_score": 43
}
```

### grpcer/ownmem → tigicion/dao-code

- **Source:** automatic (medium confidence)
- **Dominance:** 0.753

Reasons:

- covers 100% of capabilities (4/4)
- 1.41x the stars (606 vs 430)
- 58.60x the star velocity (2.9/day vs 0.0/day)
- slightly heavier setup (+9 friction, within tolerance)

Evidence:

```json
{
  "incumbent_capabilities": [
    "agent-runtime",
    "cross-agent-support",
    "mcp-support",
    "memory-context"
  ],
  "challenger_capabilities": [
    "agent-runtime",
    "cross-agent-support",
    "gui-desktop",
    "mcp-support",
    "memory-context",
    "multi-account-switching",
    "multi-agent-orchestration",
    "skills-plugins",
    "usage-analytics",
    "worktree-isolation"
  ],
  "incumbent_health": 55,
  "challenger_health": 53,
  "incumbent_setup_score": 25,
  "challenger_setup_score": 34
}
```

### LeoYeAI/talewell → mindmuxai/brain.md

- **Source:** automatic (medium confidence)
- **Dominance:** 0.622

Reasons:

- covers 100% of capabilities (5/5)
- 1.37x the stars (752 vs 548)
- 1.00x the star velocity (0.2/day vs 0.2/day)
- no harder to set up (6 vs 23 friction)

Evidence:

```json
{
  "incumbent_capabilities": [
    "agent-runtime",
    "cross-agent-support",
    "mcp-support",
    "memory-context",
    "skills-plugins"
  ],
  "challenger_capabilities": [
    "agent-runtime",
    "cross-agent-support",
    "gui-desktop",
    "mcp-support",
    "memory-context",
    "skills-plugins",
    "worktree-isolation"
  ],
  "incumbent_health": 42,
  "challenger_health": 52,
  "incumbent_setup_score": 23,
  "challenger_setup_score": 6
}
```

## The canonical example

**`magpie` vs `cc-switch` — reported as a challenger, not an elimination.** They solve the same problem, and magpie goes further by routing other models through the same agent loop. It is tempting to declare the older tool replaced. The rules refuse: magpie covers ~62% of cc-switch's capabilities and has ~4% of its stars. The pair is therefore surfaced under **Challengers**, which is where a reader deciding what to install actually benefits from seeing it — and nothing is retired on the strength of a claim the data does not support.

## Challenging a verdict

Add or edit an entry in [`config/overrides.json`](../config/overrides.json):

```json
{
  "supersede": [
    {
      "incumbent": "owner/old",
      "challenger": "owner/new",
      "note": "why the new tool strictly covers the old one"
    }
  ]
}
```

A manual edge always wins over an automatic one for the same incumbent, because a human has read both READMEs.
