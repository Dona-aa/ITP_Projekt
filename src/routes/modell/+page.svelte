<svelte:head>
    <title>Das Modell | STRAT.STUDIO</title>
</svelte:head>

<section class="mx-auto max-w-7xl px-8 py-16">

    <p class="mb-4 text-xs font-semibold tracking-[0.25em] uppercase text-[#a63232]">
        Design & Konstruktion
    </p>

    <h1 class="text-5xl font-bold tracking-tight md:text-7xl">
        Die Stratocaster<br>
        <span class="text-[#a63232]">im Detail.</span>
    </h1>

    <p class="mt-6 max-w-2xl text-lg leading-relaxed text-black/60">
        Die charakteristische Form der Fender Stratocaster,
        ihre sechs Saiten und die einzelnen Bauteile bilden
        die Grundlage unseres interaktiven 3D-Modells.
    </p>

    <div class="mt-12">

        <div class="overflow-hidden bg-[#e9e5dc]">
            <img
                src="/images/gesamtansicht.png"
                alt="Gesamtansicht der Fender Stratocaster"
                class="h-[400px] w-full object-contain md:h-[600px]"
            >
        </div>

        <div class="mt-4 flex justify-between border-b border-black/10 pb-5">
            <h2 class="font-semibold">01 — Gesamtansicht</h2>
            <span class="text-sm text-black/50">Blender Rendering</span>
        </div>

    </div>

    <div class="mt-12 grid gap-8 md:grid-cols-2">

        <div>
            <div class="overflow-hidden bg-[#e9e5dc]">
                <img
                    src="/images/detailansicht.png"
                    alt="Detailansicht der Gitarrenbauteile"
                    class="h-[380px] w-full object-cover"
                >
            </div>

            <div class="mt-4 flex justify-between border-b border-black/10 pb-5">
                <h2 class="font-semibold">02 — Detailansicht</h2>
                <span class="text-sm text-black/50">Blender Rendering</span>
            </div>

            <p class="mt-4 text-sm leading-relaxed text-black/60">
                Ein genauer Blick auf die Tonabnehmer, das Schlagbrett
                und die metallischen Bauteile der Gitarre.
            </p>
        </div>

        <div>
            <div class="overflow-hidden bg-[#e9e5dc]">
                <img
                    src="/images/perspektive.png"
                    alt="Stratocaster aus einer alternativen Perspektive"
                    class="h-[380px] w-full object-cover"
                >
            </div>

            <div class="mt-4 flex justify-between border-b border-black/10 pb-5">
                <h2 class="font-semibold">03 — Alternative Perspektive</h2>
                <span class="text-sm text-black/50">Blender Rendering</span>
            </div>

            <p class="mt-4 text-sm leading-relaxed text-black/60">
                Eine alternative Kameraposition zeigt die räumliche
                Form und die Konstruktion des Instruments.
            </p>
        </div>

    </div>

</section>

<section class="bg-[#202020] text-[#f5f3ed]">

    <div class="mx-auto grid max-w-7xl gap-12 px-8 py-20 md:grid-cols-2">

        <div>
            <p class="mb-4 text-xs font-semibold tracking-[0.25em] uppercase text-[#d98a80]">
                Hinter dem Modell
            </p>

            <h2 class="text-4xl font-bold tracking-tight md:text-5xl">
                Von Blender<br>
                in den Browser.
            </h2>
        </div>

        <div>
            <div class="border-t border-white/20 py-5">
                <h3 class="text-lg font-semibold">Blender</h3>
                <p class="mt-2 text-sm leading-relaxed text-white/60">
                    Bearbeitung des 3D-Modells, der Materialien
                    und Vorbereitung der Renderings.
                </p>
            </div>

            <div class="border-t border-white/20 py-5">
                <h3 class="text-lg font-semibold">Three.js & Threlte</h3>
                <p class="mt-2 text-sm leading-relaxed text-white/60">
                    Darstellung des 3D-Modells im Browser
                    mit interaktiver Kamerasteuerung.
                </p>
            </div>

            <div class="border-t border-white/20 py-5">
                <h3 class="text-lg font-semibold">SvelteKit & Tailwind CSS</h3>
                <p class="mt-2 text-sm leading-relaxed text-white/60">
                    Entwicklung und Gestaltung der Website
                    sowie der interaktiven Konfigurationsmöglichkeiten.
                </p>
            </div>
        </div>

    </div>

</section>

<section class="mx-auto max-w-7xl px-8 py-20 text-center">

    <h2 class="text-4xl font-bold tracking-tight">
        Jetzt bist du dran.
    </h2>

    <p class="mt-4 text-black/60">
        Entdecke das Modell in 3D und gestalte deine eigene Stratocaster.
    </p>

    <a
        href="/konfigurator"
        class="mt-8 inline-block bg-[#a63232] px-8 py-4 text-white transition hover:bg-[#202020]"
    >
        Zum Konfigurator →
    </a>

</section>