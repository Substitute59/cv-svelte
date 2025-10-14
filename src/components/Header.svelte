<script lang="ts">
    import { _, locale } from 'svelte-i18n'
    import { Avatar } from '@skeletonlabs/skeleton-svelte'
    import { MapPin, Mail, Phone, Github, Linkedin, Globe } from "@lucide/svelte"
    import profileImg from '../assets/profile.jpg'
    import cvFR from '../assets/cv-fr.pdf'
    import cvEN from '../assets/cv-en.pdf'

    function changeLocale(newLocale: string) {
        locale.set(newLocale)
    }

    const lang: string = $derived($locale || 'fr')
    const cv: string = $derived(lang === 'fr' ? cvFR : cvEN)
</script>

<header class="card preset-filled-primary-900-100 p-8 mb-4">
    <div class="flex justify-end mb-4 gap-2">
        <button
            class="btn btn-sm {lang === 'fr' ? 'preset-filled-primary-600-400' : ''}"
            onclick={() => changeLocale('fr')}
        >
            FR
        </button>
        /
        <button
            class="btn btn-sm {lang === 'en' ? 'preset-filled-primary-600-400' : ''}"
            onclick={() => changeLocale('en')}
        >
            EN
        </button>
    </div>
    <div class="flex flex-col md:flex-row items-center gap-6">
        <Avatar
            name="Jonathan DEBAERE"
            src={profileImg}
            size="w-32"
            background="bg-surface-900"
        />
        
        <div class="flex-1 text-center md:text-left">
            <h1 class="h1 text-white mb-2">Jonathan DEBAERE</h1>
            <p class="text-xl text-white/90 mb-4">{$_('header.jobTitle')}</p>
            <div class="flex flex-col md:flex-row flex-wrap gap-4 items-center justify-center md:justify-start text-sm text-white/80 mb-4">
                <a class="flex items-center gap-2 hover:text-white" target="_blank" href="mailto:jonathan.debaere@gmail.com">
                    <Mail className="w-4 h-4" />
                    jonathan.debaere@gmail.com
                </a>
                <a class="flex items-center gap-2 hover:text-white" target="_blank" href="tel:+33652085459">
                    <Phone className="w-4 h-4" />
                    +33 6 52 08 54 59
                </a>
                <a class="flex items-center gap-2 hover:text-white" target="_blank" href="https://maps.app.goo.gl/AVCkH3nZGKpAmyNn6">
                    <MapPin className="w-4 h-4" />
                    Béthencourt (59540), France
                </a>
            </div>
            <div class="flex flex-col md:flex-row flex-wrap gap-4 items-center justify-center md:justify-start text-sm text-white/80">
                <a class="flex items-center gap-2 hover:text-white" target="_blank" href="https://www.linkedin.com/in/jonathan-debaere">
                    <Linkedin className="w-4 h-4" />
                    jonathan.debaere
                </a>
                <a class="flex items-center gap-2 hover:text-white" target="_blank" href="https://github.com/Substitute59">
                    <Github className="w-4 h-4" />
                    Substitute59
                </a>
                <a class="flex items-center gap-2 hover:text-white" target="_blank" href="https://www.salesforce.com/trailblazer/jdebaere">
                    <Globe className="w-4 h-4" />
                    trailblazer/jdebaere
                </a>
            </div>
        </div>
        
        <a href="{cv}" download class="btn md:self-end">
        📥 {$_('header.download.link')}
        </a>
    </div>
</header>

<style>

</style>
