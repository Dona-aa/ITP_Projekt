<script>
    import './layout.css';

    let { children } = $props();
</script>

<svelte:head>
    <title>Stratocaster Studio</title>
</svelte:head>

<div class="min-h-screen bg-[#f5f3ed] text-[#202020]">

    <header class="border-b border-black/10">
        <nav class="mx-auto flex max-w-7xl items-center justify-between px-8 py-6">

            <a href="/" class="text-xl font-bold tracking-tight">
                STRAT<span class="text-[#a63232]">.</span>STUDIO
            </a>

            <div class="flex items-center gap-8 text-sm font-medium">

                <a href="/" class="transition hover:text-[#a63232]">
                    Startseite
                </a>

                <a href="/modell" class="transition hover:text-[#a63232]">
                    Das Modell
                </a>

                <a href="/konfigurator"
                    class="bg-[#202020] px-5 py-3 text-white transition hover:bg-[#a63232]">
                    Konfigurator
                </a>

            </div>

        </nav>
    </header>

 <main>
    {@render children()}
</main>

<footer class="border-t border-black/10">
    <div class="mx-auto flex max-w-7xl flex-col justify-between gap-8 px-8 py-10 md:flex-row md:items-center">

        <div>
            <a href="/" class="text-xl font-bold tracking-tight">
                STRAT<span class="text-[#a63232]">.</span>STUDIO
            </a>

            <p class="mt-2 text-sm text-black/50">
                Interaktiver 3D-Gitarrenkonfigurator
            </p>
        </div>

        <div class="flex gap-6 text-sm">
            <a href="/" class="hover:text-[#a63232]">Startseite</a>
            <a href="/modell" class="hover:text-[#a63232]">Das Modell</a>
            <a href="/konfigurator" class="hover:text-[#a63232]">Konfigurator</a>
        </div>

        <div class="text-sm text-black/50 md:text-right">
            <p>ITP-Projekt 2026</p>
            <p>HTL Peter Mahringer</p>
        </div>

    </div>
</footer>

</div>