<script lang="ts">
  import { editorModel } from "../model";
  import { t } from "../i18n";
  const { $sim: sim, simPatched } = editorModel;
  let { count, overlay = false }: { count: number; overlay?: boolean } = $props();
  const frame = $derived((($sim.crown % count) + count) % count);
  const turn = (steps: number) => simPatched({ crown: $sim.crown + steps });
  let lastY = 0;
  let wheelDelta = 0;

  function wheel(e: WheelEvent) {
    if (e.ctrlKey || !e.deltaY) return;
    e.preventDefault();
    wheelDelta += e.deltaMode ? Math.sign(e.deltaY) * 40 : e.deltaY;
    if (Math.abs(wheelDelta) >= 40) {
      turn(-Math.sign(wheelDelta));
      wheelDelta = 0;
    }
  }
  function drag(e: PointerEvent & { currentTarget: HTMLElement }) {
    if (!e.currentTarget.hasPointerCapture(e.pointerId)) return;
    const steps = Math.trunc((lastY - e.clientY) / 6);

    if (steps) {
      lastY -= steps * 6;
      turn(steps);
    }
  }
  function key(e: KeyboardEvent) {
    switch (e.key) {
      case "ArrowRight":
      case "ArrowUp":
        turn(1);
        break;
      case "ArrowLeft":
      case "ArrowDown":
        turn(-1);
        break;
      case "Home":
        turn(-frame);
        break;
      case "End":
        turn(count - 1 - frame);
        break;
      default:
        return;
    }
    e.preventDefault();
    e.stopPropagation();
  }
</script>

{#if overlay}
  <div
    class="crown"
    role="slider"
    tabindex="0"
    aria-label={$t.crown}
    aria-orientation="vertical"
    aria-valuemin={1}
    aria-valuemax={count}
    aria-valuenow={frame + 1}
    title={$t.crownHint}
    onpointerdown={(e) => {
      if (e.isPrimary && e.button === 0) {
        lastY = e.clientY;
        e.currentTarget.setPointerCapture(e.pointerId);
      }
    }}
    onpointermove={drag}
    onkeydown={key}
    onwheel={wheel}
  >
    <span style:transform={"rotate(" + (frame * 360) / count + "deg)"}></span>
  </div>
{:else}
  <label class="type-caption">
    <span>{frame + 1} / {count}</span>
    <input
      type="range"
      min="0"
      max={count - 1}
      value={frame}
      aria-label={$t.crown}
      aria-valuetext={String(frame + 1)}
      oninput={(e) => turn(e.currentTarget.valueAsNumber - frame)}
      onwheel={wheel}
      onkeydown={key}
    />
  </label>
  <p class="type-caption hint-xs">{$t.crownHint}</p>
{/if}

<style>
  .crown {
    position: absolute;
    left: 96%;
    top: 23%;
    transform: translate(-50%, -50%);
    width: max(11%, 2.75rem);
    aspect-ratio: 1;
    display: grid;
    place-items: center;
    cursor: ns-resize;
    touch-action: none;
    user-select: none;
    border-radius: 50%;
  }
  .crown span {
    width: 76%;
    aspect-ratio: 1;
    border-radius: 50%;
    border: 2px solid var(--color-text);
    background: oklch(from var(--color-background) l c h / 55%);
    display: flex;
    justify-content: center;
  }
  .crown span::before {
    content: "";
    height: 36%;
    width: 14%;
    border-radius: 1rem;
    background: var(--color-accent);
  }
  .crown:hover span,
  .crown:focus-visible span {
    border-color: var(--color-accent);
  }
  label {
    display: grid;
    gap: 0.5rem;
  }
  input {
    width: 100%;
    accent-color: var(--color-text);
  }
</style>
