<svelte:head>
    <title>Das Modell | STRAT.STUDIO</title>
</svelte:head>

<section class="mx-auto max-w-7xl px-8 py-16">

    <p class="mb-4 text-xs font-semibold tracking-[0.25em] uppercase text-[#a63232]">
        Hinter dem Design
    </p>

    <h1 class="text-6xl font-bold tracking-tight md:text-8xl">
        Das Modell.
    </h1>

    <p class="mt-6 max-w-2xl text-lg leading-relaxed text-black/60">
        Die Fender Stratocaster als detailliertes 3D-Modell.
        Von der Bearbeitung in Blender bis zur interaktiven Darstellung
        im Browser.
    </p>

</section>

<section class="mx-auto max-w-7xl px-8 pb-20">

    <div class="grid items-center gap-12 lg:grid-cols-2">

        <div>
            <img
                src="/images/gesamtansicht.png"
                alt="Gesamtansicht der Fender Stratocaster"
                class="aspect-square w-full object-cover"
            >

            <p class="mt-4 text-xs tracking-widest text-black/50 uppercase">
                Rendering 01 — Gesamtansicht
            </p>
        </div>

        <div>
            <p class="text-xs tracking-widest text-[#a63232] uppercase">
                01 / Gesamtansicht
            </p>

            <h2 class="mt-4 text-5xl font-bold tracking-tight">
                Eine charakteristische Form.
            </h2>

            <p class="mt-6 leading-relaxed text-black/60">
                Der geschwungene Korpus, die sechs Saiten und die
                typische Anordnung der Tonabnehmer prägen das Design
                der Stratocaster.
            </p>

            <p class="mt-4 leading-relaxed text-black/60">
                Die ursprüngliche Konfiguration kombiniert eine
                dunkelblaue Metallic-Lackierung mit einem weißen
                Schlagbrett, Holztexturen und verchromten Bauteilen.
            </p>

            <div class="mt-8 space-y-4 border-t border-black/10 pt-6">

                <div class="flex justify-between text-sm">
                    <span class="text-black/50">Instrument</span>
                    <span class="font-medium">Fender Stratocaster</span>
                </div>

                <div class="flex justify-between text-sm">
                    <span class="text-black/50">Lackierung</span>
                    <span class="font-medium">Navy Blue Metallic</span>
                </div>

                <div class="flex justify-between text-sm">
                    <span class="text-black/50">Schlagbrett</span>
                    <span class="font-medium">White Plastic</span>
                </div>

                <div class="flex justify-between text-sm">
                    <span class="text-black/50">Hardware</span>
                    <span class="font-medium">Chrome</span>
                </div>

            </div>
        </div>

    </div>

</section>

<section class="border-y border-black/10 bg-[#e9e5dc]">

    <div class="mx-auto max-w-7xl px-8 py-20">

        <div class="mb-10">
            <p class="text-xs tracking-widest text-[#a63232] uppercase">
                Weitere Perspektiven
            </p>

            <h2 class="mt-4 text-5xl font-bold tracking-tight">
                Mehr als eine Ansicht.
            </h2>
        </div>

        <div class="grid gap-8 md:grid-cols-2">

            <div>
                <img
                    src="/images/detailansicht.png"
                    alt="Detailansicht des Gitarrenkorpus"
                    class="aspect-square w-full object-cover"
                    loading="lazy"
                >

                <p class="mt-5 text-xs tracking-widest text-black/50 uppercase">
                    Rendering 02
                </p>

                <h3 class="mt-2 text-2xl font-bold">
                    Detailansicht
                </h3>

                <p class="mt-3 text-sm leading-relaxed text-black/60">
                    Eine Nahaufnahme der Tonabnehmer, Saiten,
                    Regler, Gitarrenbrücke und des Tremolohebels.
                </p>
            </div>

            <div>
                <img
                    src="/images/perspektive.png"
                    alt="Fender Stratocaster aus einer alternativen Perspektive"
                    class="aspect-square w-full object-cover"
                    loading="lazy"
                >

                <p class="mt-5 text-xs tracking-widest text-black/50 uppercase">
                    Rendering 03
                </p>

                <h3 class="mt-2 text-2xl font-bold">
                    Alternative Perspektive
                </h3>

                <p class="mt-3 text-sm leading-relaxed text-black/60">
                    Eine seitliche Perspektive, welche die räumliche
                    Form und Tiefe des Gitarrenkorpus hervorhebt.
                </p>
            </div>

        </div>

    </div>

</section>

<section class="mx-auto max-w-7xl px-8 py-24">

    <p class="text-xs tracking-widest text-[#a63232] uppercase">
        Technische Umsetzung
    </p>

    <h2 class="mt-4 text-5xl font-bold tracking-tight md:text-6xl">
        Von Blender ins Web.
    </h2>

    <div class="mt-12 grid gap-8 md:grid-cols-2 lg:grid-cols-4">

        <div class="border-t border-black/20 pt-6">
            <p class="text-sm text-[#a63232]">01</p>

            <h3 class="mt-3 text-xl font-bold">Blender</h3>

            <p class="mt-4 text-sm leading-relaxed text-black/60">
                Bearbeitung des 3D-Modells, Anpassung der Materialien,
                Erstellung eines Shape Keys und drei verschiedene Renderings.
            </p>
        </div>

        <div class="border-t border-black/20 pt-6">
            <p class="text-sm text-[#a63232]">02</p>

            <h3 class="mt-3 text-xl font-bold">GLB-Export</h3>

            <p class="mt-4 text-sm leading-relaxed text-black/60">
                Export der Geometrie, Materialien, Texturen und
                Morph Targets für die Verwendung im Browser.
            </p>
        </div>

        <div class="border-t border-black/20 pt-6">
            <p class="text-sm text-[#a63232]">03</p>

            <h3 class="mt-3 text-xl font-bold">Three.js & Threlte</h3>

            <p class="mt-4 text-sm leading-relaxed text-black/60">
                Interaktive 3D-Darstellung mit Beleuchtung,
                Materialänderungen, Zoom und Perspektivwechsel.
            </p>
        </div>

        <div class="border-t border-black/20 pt-6">
            <p class="text-sm text-[#a63232]">04</p>

            <h3 class="mt-3 text-xl font-bold">SvelteKit</h3>

            <p class="mt-4 text-sm leading-relaxed text-black/60">
                Entwicklung der Website und der wiederverwendbaren
                Konfigurator-Komponente mit Tailwind CSS.
            </p>
        </div>

    </div>

</section>

<section class="bg-[#202020] text-[#f5f3ed]">

    <div class="mx-auto grid max-w-7xl items-center gap-12 px-8 py-20 lg:grid-cols-2">

        <div>
            <p class="text-xs tracking-widest text-white/50 uppercase">
                Morph Target
            </p>

            <h2 class="mt-4 text-5xl font-bold tracking-tight">
                Geometrie in Bewegung.
            </h2>

            <p class="mt-6 leading-relaxed text-white/60">
                Mithilfe eines Shape Keys wurde in Blender eine
                alternative Position des Tremolohebels erstellt.
                Im Konfigurator lässt sich die Geometrie des Hebels
                über einen Schieberegler verändern.
            </p>

            <a
                href="/konfigurator"
                class="mt-8 inline-block bg-[#a63232] px-8 py-4 font-medium text-white transition hover:bg-white hover:text-black"
            >
                Selbst ausprobieren →
            </a>
        </div>

        <div class="grid grid-cols-3 gap-3">

            <div class="border border-white/20 px-4 py-10 text-center">
                <p class="text-4xl font-bold">0°</p>
                <p class="mt-3 text-xs text-white/50">
                    Ausgangsposition
                </p>
            </div>

            <div class="border border-white/20 px-4 py-10 text-center">
                <p class="text-4xl font-bold">15°</p>
                <p class="mt-3 text-xs text-white/50">
                    Zwischenposition
                </p>
            </div>

            <div class="border border-white/20 px-4 py-10 text-center">
                <p class="text-4xl font-bold">30°</p>
                <p class="mt-3 text-xs text-white/50">
                    Endposition
                </p>
            </div>

        </div>

    </div>

</section>