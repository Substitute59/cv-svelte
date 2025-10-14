<script lang="ts">
    import { _ } from 'svelte-i18n'
</script>

<div class="card p-6 mb-6 text-center preset-tonal">
    <h2 class="h2 mb-4 text-primary-900">{$_('about.title')}</h2>
    <p class="text-primary">{@html $_('about.text')}</p>
</div>

<style>

</style>
