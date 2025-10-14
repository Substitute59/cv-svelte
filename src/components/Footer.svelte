<script lang="ts">
    import { _, locale } from 'svelte-i18n'
    import LucideIcon from './LucideIcon.svelte'
    import hobbiesData from '../datas/hobbies.json'

    interface Hobby {
        icon: string
        name: {
            [key: string]: string
            en: string
            fr: string
        }
    }

    const hobbies: Hobby[] = hobbiesData.hobbies

    function formatHobby(text: string) {
        return text.split('\n')
    }

    const lang: string = $derived($locale || 'fr')
</script>

<footer class="card preset-filled-primary-900-100 p-8 grid md:grid-cols-3 mt-4 gap-3">
    {#each hobbies as hobby}
        <div class="flex items-center gap-3">
            <LucideIcon name={hobby.icon} />
            <div class="flex flex-col">
                <p class="text-lg text-white">{formatHobby(hobby.name[lang])[0]}</p>
                <p>{formatHobby(hobby.name[lang])[1]}</p>
            </div>
        </div>
    {/each}
</footer>

<style>

</style>
