<!-- Relics to run for the farming board (src/tasks.rs relic_runs): the parts its equipment still
     misses, and the relics that drop them, most likely first. When a squad opens the same relic,
     each relic rolls on its own and everyone may pick any of the rewards. -->
<script lang="ts" module>
  const st = $state({ part: "", squad: "1" as "1" | "2" | "3" | "4", tab: "" as "" | "held" | "farm" });
</script>

<script lang="ts">
  import { app, openDetails } from "../lib/app.svelte";
  import { fmt } from "../lib/format";
  import { loader } from "../lib/loader.svelte";
  import type { RelicRun } from "../types/RelicRun";
  import type { RelicRuns } from "../types/RelicRuns";
  import Art from "./Art.svelte";
  import Era from "./Era.svelte";
  import Icon from "./Icon.svelte";
  import Seg from "./Seg.svelte";

  const plan = loader<RelicRuns>("tasks/relics", ["catalog", "tasks", "inventory", "world"]);
  // A mission changes the board without a topic of its own: follow its signature, as the board does.
  let sig: string | undefined;
  $effect(() => {
    const now = app.state?.tasks.sig;
    if (sig && now && now !== sig) plan.refresh();
    sig = now;
  });

  const SQUAD = [["1", "Solo"], ["2", "2"], ["3", "3"], ["4", "4"]] as const;
  const PAGE = 8;
  let shown = $state(PAGE);

  /** Percent per opening, for one player, of what is asked: one part or any missing part. */
  const chanceOf = (r: RelicRun) => (st.part ? (r.parts.find((p) => p.uid === st.part)?.chance ?? null) : r.chance);
  /** The missing parts a row names: the one asked for, or all it drops. */
  const partsOf = (r: RelicRun) => (st.part ? r.parts.filter((p) => p.uid === st.part) : r.parts);
  /** n players opening the same relic: the chance a part is among their n rewards. */
  const squad = (p: number | null) => (p == null ? null : 100 * (1 - (1 - p / 100) ** Number(st.squad)));
  /** Two decimals, as the drop tables print them; never 0% or 100% for what is neither. */
  const pct = (p: number | null) => {
    if (p == null) return "Unknown";
    const r = Number(p.toFixed(2));
    return p > 0 && r === 0 ? "<0.01%" : p < 100 && r === 100 ? ">99.99%" : `${r}%`;
  };
  /** A vaulted relic not held drops from no mission any more: the engine puts it last. */
  const unfarmable = (r: RelicRun) => r.vaulted && r.owned === 0;

  const runs = $derived.by(() => {
    const all = (plan.data?.runs ?? []).filter((r) => !st.part || r.parts.some((p) => p.uid === st.part));
    // The engine's order is for any missing part; one part asked sorts by its own chance.
    const sorted = st.part
      ? [...all].sort((a, b) => Number(unfarmable(a)) - Number(unfarmable(b)) || (chanceOf(b) ?? -1) - (chanceOf(a) ?? -1))
      : all;
    return { held: sorted.filter((r) => r.owned > 0), farm: sorted.filter((r) => r.owned === 0) };
  });
  // Held relics first, unless there are none for what is asked.
  const tab = $derived(st.tab || (runs.held.length ? "held" : "farm"));
  const rows = $derived(tab === "held" ? runs.held : runs.farm);
  const tabs = $derived([["held", `Held ${fmt(runs.held.length)}`], ["farm", `To farm ${fmt(runs.farm.length)}`]] as const);
  // A part no longer missing is not a filter any more.
  $effect(() => {
    if (st.part && plan.data && !plan.data.parts.some((p) => p.uid === st.part)) st.part = "";
  });
  $effect(() => {
    void st.part, tab;
    shown = PAGE;
  });
</script>

{#if plan.data?.parts.length}
  {@const data = plan.data}
  <section class="card relic-plan" aria-labelledby="relic-plan-title">
    <div class="card-head">
      <h2 id="relic-plan-title">Relics to run <span class="count">{fmt(data.parts.length)} {data.parts.length === 1 ? "part" : "parts"} missing</span></h2>
      <span class="grow"></span>
      <select aria-label="Part to farm" bind:value={st.part}>
        <option value="">Any missing part</option>
        {#each data.parts as p (p.uid)}<option value={p.uid}>{p.name}{p.need > 1 ? ` (${p.need} more)` : ""}</option>{/each}
      </select>
      <Seg options={SQUAD} bind:value={st.squad} label="Squad opening the same relic" />
    </div>
    {#if !data.inventoryKnown}<p class="callout">No inventory loaded: a part or relic counts as held only where you set a count by hand.</p>{/if}
    <div class="plan-tabs"><Seg options={tabs} bind:value={() => tab, (v) => (st.tab = v)} label="Relics" />
      <span class="muted">{st.squad === "1" ? "Chance per opening." : `Chance a part is among the rewards when ${st.squad} players open it.`}</span></div>
    {#if rows.length}
      <div class="list">
        {#each rows.slice(0, shown) as r (r.relic + r.refinement)}
          {@const p = squad(chanceOf(r))}
          {@const named = partsOf(r)}
          <button type="button" class="list-row click" onclick={() => openDetails(r.relic)}>
            <Art src={r.image} cls="sm" />
            <span class="main">
              <span class="t">{r.relic} {r.refinement}</span>
              <span class="s" title={named.map((x) => `${x.name}: ${pct(x.chance)}`).join("\n")}>{named.map((x) => x.name).join(", ")}</span>
            </span>
            <span class="plan-tags">
              {#if r.open}<span class="pill" title="A fissure that takes this relic is open now"><Icon name="fissures" /><span class="lbl">Crack now</span></span>{/if}
              {#if r.owned}<span class="pill lotus">{fmt(r.owned)} held</span>{:else if r.vaulted}<span class="pill vaulted">Vaulted</span>{/if}
              <Era era={r.era} />
            </span>
            <b class="plan-chance" class:unknown={p == null}>{pct(p)}</b>
          </button>
        {/each}
      </div>
      {#if rows.length > shown}<button type="button" class="plan-more" onclick={() => (shown += PAGE * 2)}>Show more ({fmt(rows.length - shown)})</button>{/if}
    {:else}
      <div class="muted plan-empty">{tab === "held" ? "No relic you hold drops it. The other tab lists those to farm." : "Every relic that drops it is one you hold."}</div>
    {/if}
  </section>
{/if}
