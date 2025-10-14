<script lang="ts">
    import { _, locale} from 'svelte-i18n'
    import skillsData from '../datas/skills.json'
    import ProgressCircle from './ProgressCircle.svelte';

    interface Skill {
        label: {
            [key: string]: string
            en: string
            fr: string
        }
        values: {
            [key: string]: number | undefined
        }
    }

    const skills: Skill[] = skillsData.skills
    const lang: string = $derived($locale || 'fr')
</script>

<h2 class="h2 text-center mb-6 text-primary-900">{$_('skills.title')}</h2>
{#each skills as skill}
    <div class="mb-6 border-l-4 border-primary-900 pl-6">
        <h3 class="h4 text-primary-800-200 mb-4">{skill.label[lang]}</h3>
        <div class="flex flex-wrap justify-center gap-3">
            {#each Object.keys(skill.values) as value}
                <div class="size-[150px]">
                    <ProgressCircle value={skill.values[value]}>
                        <p class="text-center leading-4">{@html value}</p>
                    </ProgressCircle>
                </div>
            {/each}
        </div>
    </div>
{/each}

<style>
    
</style>
