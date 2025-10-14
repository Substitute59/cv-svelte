<script lang="ts">
    import { _, locale} from 'svelte-i18n'
    import languagesData from '../datas/languages.json'
    import ProgressCircle from './ProgressCircle.svelte';

    interface Language {
        name: string
        level: string
        value: number
    }

    const languages: Language[] = languagesData.languages
    const lang: string = $derived($locale || 'fr')
</script>

<h2 class="h2 text-center mb-6 text-primary-900">{$_('languages.title')}</h2>
<div class="flex flex-wrap justify-center gap-3">
    {#each languages as language}
        <div class="size-[150px]">
            <ProgressCircle value={language.value}>
                <p class="text-center">{language.name}</p>
                <p class="text-xs text-center">({language.level})</p>
            </ProgressCircle>
        </div>
    {/each}
</div>

<style>
    
</style>
