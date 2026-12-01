<script>
    import './layout.css';

    let { children } = $props();
</script>

<svelte:head>
    <title>Stratocaster Studio</title>
</svelte:head>

<div class="flex min-h-screen flex-col bg-[#f5f3ed] text-[#202020]">

    <header class="border-b border-black/10">
        <nav class="mx-auto flex max-w-7xl flex-wrap items-center justify-between gap-5 px-5 py-6 md:px-8">

            <a href="/" class="text-xl font-bold tracking-tight">
                STRAT<span class="text-[#a63232]">.</span>STUDIO
            </a>

            <div class="flex flex-wrap items-center gap-4 text-sm font-medium md:gap-8">

                <a href="/" class="transition hover:text-[#a63232]">
                    Startseite
                </a>

                <a href="/modell" class="transition hover:text-[#a63232]">
                    Das Modell
                </a>

                <a
                    href="/konfigurator"
                    class="bg-[#202020] px-4 py-3 text-white transition hover:bg-[#a63232] md:px-5"
                >
                    Konfigurator
                </a>

            </div>

        </nav>
    </header>

    <main class="flex-1">
        {@render children()}
    </main>

    <footer class="border-t border-black/10">
        <div class="mx-auto flex max-w-7xl flex-col justify-between gap-8 px-5 py-10 md:flex-row md:items-center md:px-8">

            <div>
                <a href="/" class="text-xl font-bold tracking-tight">
                    STRAT<span class="text-[#a63232]">.</span>STUDIO
                </a>

                <p class="mt-2 text-sm text-black/50">
                    Interaktiver 3D-Gitarrenkonfigurator
                </p>
            </div>

            <div class="flex flex-wrap gap-5 text-sm">
                <a href="/" class="hover:text-[#a63232]">
                    Startseite
                </a>

                <a href="/modell" class="hover:text-[#a63232]">
                    Das Modell
                </a>

                <a href="/konfigurator" class="hover:text-[#a63232]">
                    Konfigurator
                </a>
            </div>

            <div class="text-sm text-black/50 md:text-right">
                <p>ITP-Projekt 2026</p>
                <p>HTL Peter Mahringer</p>
            </div>

        </div>
    </footer>

</div>