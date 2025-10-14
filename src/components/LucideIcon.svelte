<script lang="ts">
  import * as icons from '@lucide/svelte'
  
  let { name, ...props } = $props()
  const Icon = (icons as any)[name]
</script>

<Icon {...props} />
