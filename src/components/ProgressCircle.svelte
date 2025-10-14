<script lang="ts">
  let {value = 0, children} = $props()
  let max:number = 100;

  function progressPath() {
    if (value <= 0) {
      return "";
    } else if (value >= max) {
      return "M50,5A45 45 0 1 1 49.9999 5";
    } else {
      const angle = Math.PI * 2 * (value / max);
      const x = 50 + Math.cos(angle - Math.PI / 2) * 45;
      const y = 50 + Math.sin(angle - Math.PI / 2) * 45;

      let path = "M50,5";

      if (angle > Math.PI) {
        path += "A45 45 0 0 1 50 95";
      }

      path += `A45 45 0 0 1 ${x} ${y}`;

      return path;
    }
  };
</script>

<style>
  svg {
    fill: transparent;
    height: 100%;
    position: absolute;
    stroke-linecap: round;
    width: 100%;
  }
  path:first-child {
    stroke: var(--color-primary-50);
    stroke-width: 9px;
  }
  path:last-child {
    stroke: var(--color-primary-900);
    stroke-width: 10px;
  }
</style>
<div class="size-full relative">
  <svg viewBox="0 0 100 100">
    <path d="M50,5A45 45 0 1 1 49.9999 5" />
    <path d="{progressPath()}" />
  </svg>
  <div class="size-full relative flex flex-col items-center justify-center">
    {#if children}
      {@render children()}
    {:else}
      {value}
    {/if}
  </div>
</div>
