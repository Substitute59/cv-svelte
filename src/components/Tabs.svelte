<script lang="ts">
    import { _ } from 'svelte-i18n'
    import type { TabKey } from '../types/tab-types'

    let { activeTab, changeActiveTab }: {
        activeTab: TabKey
        changeActiveTab: (newActiveTab: TabKey) => void
    } = $props()
</script>

<div class="card mb-6">
    <div class="flex flex-col md:flex-row justify-center">
        <button
            class="btn"
            class:preset-filled={activeTab === 'experiences'}
            onclick={() => changeActiveTab('experiences')}
        >
            💼 {$_('experiences.title')}
        </button>
        <button
            class="btn"
            class:preset-filled={activeTab === 'skills'}
            onclick={() => changeActiveTab('skills')}
        >
            🛠️ {$_('skills.title')}
        </button>
        <button
            class="btn"
            class:preset-filled={activeTab === 'education'}
            onclick={() => changeActiveTab('education')}
        >
            🎓 {$_('education.title')}
        </button>
        <button
            class="btn"
            class:preset-filled={activeTab === 'languages'}
            onclick={() => changeActiveTab('languages')}
        >
            🎓 {$_('languages.title')}
        </button>
    </div>
</div>

<style>

</style>
