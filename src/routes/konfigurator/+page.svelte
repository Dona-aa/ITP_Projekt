<script>
    import Konfigurator from '#lib/components/Konfigurator.svelte';

    let bodyColor = $state('#a63232');
    let selectedPickguard = $state(0);

    const colors = [
        { name: 'Fiesta Red', value: '#a63232' },
        { name: 'Black', value: '#151515' },
        { name: 'Olympic White', value: '#e6d9bd' },
        { name: 'Lake Placid Blue', value: '#416b8c' },
        { name: 'Surf Green', value: '#91b5a1' }
    ];

    const pickguards = [
        {
            name: 'White Plastic',
            color: '#f5f3ed',
            metalness: 0
        },
        {
            name: 'Black Plastic',
            color: '#151515',
            metalness: 0
        },
        {
            name: 'Brushed Aluminium',
            color: '#b8b8b8',
            metalness: 0.7
        }
    ];
</script>

<svelte:head>
    <title>Konfigurator | STRAT.STUDIO</title>
</svelte:head>

<section class="mx-auto max-w-7xl px-8 py-12">

    <a href="/" class="text-sm text-black/50 hover:text-[#a63232]">
        ← Zurück zur Startseite
    </a>

    <div class="mt-8 mb-10">
        <p class="mb-3 text-xs font-semibold tracking-[0.25em] uppercase text-[#a63232]">
            Custom Shop
        </p>

        <h1 class="text-5xl font-bold tracking-tight md:text-6xl">
            Deine Stratocaster.
        </h1>

        <p class="mt-4 text-black/60">
            Gestalte deine Fender Stratocaster nach deinen Vorstellungen.
        </p>
    </div>

    <div class="grid gap-8 lg:grid-cols-[2fr_1fr]">

        <div class="relative min-h-[600px] bg-[#e9e5dc]">

            <div class="absolute top-6 left-6">
                <p class="text-xs tracking-widest text-black/50">
                    FENDER STRATOCASTER
                </p>
                <p class="mt-1 text-sm font-medium">
                    Interaktive 3D-Ansicht
                </p>
            </div>

            <Konfigurator
                {bodyColor}
                pickguardColor={pickguards[selectedPickguard].color}
                pickguardMetalness={pickguards[selectedPickguard].metalness}
            />

            <div class="absolute bottom-6 left-6 text-xs text-black/50">
                Ziehen zum Drehen · Scrollen zum Zoomen
            </div>

        </div>

        <aside class="border border-black/10 p-8">

            <p class="text-xs tracking-widest uppercase text-[#a63232]">
                Individualisierung
            </p>

            <h2 class="mt-3 text-3xl font-bold">
                Konfiguration
            </h2>

           <div class="mt-8 border-t border-black/10 py-6">
                <h3 class="font-semibold">01 — Korpusfarbe</h3>

                <p class="mt-2 text-sm text-black/50">
                    {colors.find(color => color.value === bodyColor)?.name}
                </p>

                <div class="mt-5 flex flex-wrap gap-3">
                    {#each colors as color}
                        <button
                            class="size-10 rounded-full border border-black/10 transition hover:scale-110"
                            class:ring-2={bodyColor === color.value}
                            class:ring-offset-4={bodyColor === color.value}
                            style:background-color={color.value}
                            onclick={() => bodyColor = color.value}
                            aria-label={color.name}
                            aria-pressed={bodyColor === color.value}
                            title={color.name}
                        ></button>
                    {/each}
                </div>
            </div>

            <div class="border-t border-black/10 py-6">

                <h3 class="font-semibold">02 — Schlagbrett</h3>

                <div class="mt-4 space-y-2">
                    {#each pickguards as pickguard, index}

                        <button
                            onclick={() => selectedPickguard = index}
                            aria-pressed={selectedPickguard === index}
                            class="flex w-full items-center gap-3 border px-4 py-3 text-left text-sm transition hover:border-black
                            {selectedPickguard === index
                                ? 'border-black bg-black/5'
                                : 'border-black/10'}"
                        >
                            <span
                                class="size-6 border border-black/10"
                                style:background-color={pickguard.color}
                            ></span>

                            {pickguard.name}
                        </button>

                    {/each}
                </div>

            </div>

            <div class="border-t border-black/10 py-6">
                <h3 class="font-semibold">03 — Hardware</h3>
            </div>

            <div class="border-t border-black/10 py-6">
                <h3 class="font-semibold">04 — Tremolohebel</h3>
            </div>

            <button
                class="mt-6 w-full border border-black/20 px-6 py-3 text-sm transition hover:bg-[#202020] hover:text-white"
            >
                Konfiguration zurücksetzen
            </button>

        </aside>

    </div>

</section>