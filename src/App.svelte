<script lang="ts">
  import type { TabKey } from './types/tab-types'
  import Header from "./components/Header.svelte"
  import About from "./components/About.svelte"
  import Education from "./components/Education.svelte"
  import Experiences from "./components/Experiences.svelte"
  import Footer from "./components/Footer.svelte"
  import Languages from "./components/Languages.svelte"
  import Skills from "./components/Skills.svelte"
  import Tabs from "./components/Tabs.svelte"

  let activeTab: TabKey = $state('experiences')

  function changeActiveTab(newActiveTab: TabKey): void {
    activeTab = newActiveTab
  }
  const components = {
    experiences: Experiences,
    skills: Skills,
    education: Education,
    languages: Languages
  }
  let ActiveComponent = $derived(components[activeTab])
</script>

<div class="container mx-auto max-w-6xl p-4">
  <Header />
  <main>
    <About />
    <Tabs {changeActiveTab} {activeTab} />
    <div class="card preset-outlined-primary-900-100 p-6">
      <ActiveComponent />
    </div>
  </main>
  <Footer />
</div>

<style>
  
</style>
