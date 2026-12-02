<script>
    import Konfigurator from '#lib/components/Konfigurator.svelte';

    let bodyColor = $state('#192e4d');
    let selectedPickguard = $state(0);
    let hardwareColor = $state('#d9d9d9');
    let tremoloAngle = $state(0);

    const colors = [
        { name: 'Navy Blue Metallic', value: '#192e4d' },
        { name: 'Fiesta Red', value: '#a63232' },
        { name: 'Black', value: '#151515' },
        { name: 'Olympic White', value: '#e6d9bd' },
        { name: 'Lake Placid Blue', value: '#416b8c' },
        { name: 'Surf Green', value: '#91b5a1' }
    ];

    const pickguards = [
        { name: 'White Plastic', color: '#f5f3ed', metalness: 0 },
        { name: 'Black Plastic', color: '#151515', metalness: 0 },
        { name: 'Brushed Aluminium', color: '#b8b8b8', metalness: 0.7 }
    ];

    const hardwareOptions = [
        { name: 'Chrome', color: '#d9d9d9' },
        { name: 'Black', color: '#252525' },
        { name: 'Gold', color: '#c5a353' }
    ];

    function resetConfiguration() {
        bodyColor = '#192e4d';
        selectedPickguard = 0;
        hardwareColor = '#d9d9d9';
        tremoloAngle = 0;
    }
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

    <div class="grid items-start gap-8 lg:grid-cols-[2fr_1fr]">

        <div class="relative min-h-150 bg-[#e9e5dc] lg:sticky lg:top-6">

            <div class="pointer-events-none absolute top-6 left-6 z-10">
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
                {hardwareColor}
                {tremoloAngle}
            />

            <div class="pointer-events-none absolute bottom-6 left-6 text-xs text-black/50">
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

            <!-- Korpusfarbe -->

            <div class="mt-8 border-t border-black/10 py-6">

                <h3 class="font-semibold">01 — Korpusfarbe</h3>

                <p class="mt-2 text-sm text-black/50">
                    {colors.find(color => color.value === bodyColor)?.name}
                </p>

                <div class="mt-5 flex flex-wrap gap-3">

                    {#each colors as color}
                        <button
                            class="size-10 cursor-pointer rounded-full border border-black/10 transition hover:scale-110"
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

            <!-- Schlagbrett -->

            <div class="border-t border-black/10 py-6">

                <h3 class="font-semibold">02 — Schlagbrett</h3>

                <div class="mt-4 space-y-2">

                    {#each pickguards as pickguard, index}
                        <button
                            onclick={() => selectedPickguard = index}
                            aria-pressed={selectedPickguard === index}
                            class="flex w-full cursor-pointer items-center gap-3 border px-4 py-3 text-left text-sm transition hover:border-black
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

            <!-- Hardware -->

            <div class="border-t border-black/10 py-6">

                <h3 class="font-semibold">03 — Hardware</h3>

                <div class="mt-4 grid grid-cols-3 gap-2">

                    {#each hardwareOptions as hardware}
                        <button
                            onclick={() => hardwareColor = hardware.color}
                            aria-pressed={hardwareColor === hardware.color}
                            class="flex cursor-pointer flex-col items-center gap-3 border px-3 py-4 text-xs transition hover:border-black
                            {hardwareColor === hardware.color
                                ? 'border-black bg-black/5'
                                : 'border-black/10'}"
                        >
                            <span
                                class="size-8 rounded-full border border-black/10"
                                style:background-color={hardware.color}
                            ></span>

                            {hardware.name}
                        </button>
                    {/each}

                </div>

            </div>

            <!-- Tremolohebel -->

            <div class="border-t border-black/10 py-6">

                <h3 class="font-semibold">04 — Tremolohebel</h3>

                <p class="mt-2 text-sm text-black/50">
                    Position des Tremolohebels anpassen.
                </p>

                <div class="mt-5 flex items-center justify-between">

                    <label for="tremolo" class="text-sm text-black/60">
                        Winkel
                    </label>

                    <span class="font-semibold text-[#a63232]">
                        {tremoloAngle}°
                    </span>

                </div>

                <input
                    id="tremolo"
                    type="range"
                    min="0"
                    max="30"
                    step="1"
                    bind:value={tremoloAngle}
                    class="mt-4 w-full cursor-pointer accent-[#a63232]"
                />

                <div class="mt-2 flex justify-between text-xs text-black/40">
                    <span>0°</span>
                    <span>15°</span>
                    <span>30°</span>
                </div>

            </div>

            <button
                onclick={resetConfiguration}
                class="mt-6 w-full cursor-pointer border border-black/20 px-6 py-3 text-sm transition hover:bg-[#202020] hover:text-white"
            >
                Konfiguration zurücksetzen
            </button>

        </aside>

    </div>

</section>