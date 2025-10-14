<script lang="ts">
    import { _, locale} from 'svelte-i18n'
    import educationData from '../datas/education.json'

    interface EducationEntry {
        title: {
            [key: string]: string
            en: string
            fr: string
        }
        subtitle: {
            [key: string]: string
            en: string
            fr: string
        }
        description: {
            [key: string]: string
            en: string
            fr: string
        }
    }

    const education: EducationEntry[] = educationData.entries

    const lang: string = $derived($locale || 'fr')
</script>

<h2 class="h2 text-center mb-6 text-primary-900">{$_('education.title')}</h2>
{#each education as educ}
    <div class="mb-6 border-l-4 border-primary-900 pl-6">
        <h3 class="h4 text-primary-800">{educ.title[lang]}</h3>
        <p class="text-primary-600 font-bold">{educ.subtitle[lang]}</p>
        <p class="text-sm text-surface-500 mb-2">{@html educ.description[lang]}</p>
    </div>
{/each}

<style>
    
</style>
