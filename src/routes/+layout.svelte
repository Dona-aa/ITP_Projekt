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

</div>