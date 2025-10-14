<script lang="ts">
    import { _, locale } from 'svelte-i18n'
    import experiencesData from '../datas/experiences.json'

    interface Experience {
        company: string
        position: {
        [key: string]: string
        en: string
        fr: string
        }
        date: {
        [key: string]: string
        en: string
        fr: string
        }
        missions: {
        [key: string]: string[]
        en: string[]
        fr: string[]
        }
        mode: string
        platforms: {
        primary: string
        secondary: string
        }
        clients: string[]
    }

    const experiences: Experience[] = experiencesData.experiences
    const lang: string = $derived($locale || 'fr')
</script>

<h2 class="h2 text-center mb-6 text-primary-900">{$_('experiences.title')}</h2>
{#each experiences as exp}
    <div class="mb-6 border-l-4 border-primary-900 pl-6">
        <h3 class="h4 text-primary-800">{exp.position[lang]}</h3>
        <p class="text-primary-600 font-bold">{exp.company}</p>
        <p class="text-sm text-surface-500 mb-2">{exp.date[lang]}</p>
        <ul class="pl-4 mb-4 list-disc">
            {#each exp.missions[lang] as mission}
                <li>{mission}</li>
            {/each}
        </ul>
        <p class="text-xs">{$_('experiences.mode.title')} {exp.mode}</p>
        <p class="text-xs">{$_('experiences.platforms.primary.title')} {exp.platforms.primary}</p>
        <p class="text-xs">{$_('experiences.platforms.secondary.title')} {exp.platforms.secondary}</p>
        <p class="text-xs">{$_('experiences.clients.title')} {exp.clients.join(', ')}, ...</p>
    </div>
{/each}

<style>

</style>
