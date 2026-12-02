<script>
    import { Canvas, T } from '@threlte/core';
    import { OrbitControls, Environment } from '@threlte/extras';
    import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
    import { Group, Mesh, MeshStandardMaterial } from 'three';
    import { onMount } from 'svelte';
    import Loading from '#lib/components/Loading.svelte';

    let {
        bodyColor = '#192e4d',
        pickguardColor = '#f5f3ed',
        pickguardMetalness = 0,
        hardwareColor = '#d9d9d9',
        tremoloAngle = 0
    } = $props();

    /** @type {Group | null} */
    let model = $state.raw(null);

    let error = $state(false);

    /** @type {Record<string, string>} */
    const materialColors = {
        'Wood body': '#c49b70',
        'Black plastic': '#151515',
        'Metal': '#d9d9d9',
        'Light strings': '#dedede',
        'Bold string': '#c4b7a0',
        'Pickup': '#eee5d5',
        'Metal_Dark': '#777777',
        'Blurred metal': '#b8b8b8',
        'Pegs': '#d9d9d9',
        'Screw': '#b8b8b8',
        'Backplate': '#f5f3ed',
        'Tone': '#f5f3ed',
        'Volume': '#f5f3ed',
        'Input': '#d9d9d9',
        'White': '#f5f3ed'
    };

    const metalMaterials = [
        'Metal',
        'Metal_Dark',
        'Blurred metal',
        'Pegs',
        'Screw',
        'Input',
        'Light strings',
        'Bold string'
    ];

    const hardwareMaterials = [
        'Bridge',
        'Metal',
        'Pegs',
        'Input',
        'Blurred metal'
    ];

    onMount(() => {
        const loader = new GLTFLoader();

        loader.load(
            '/models/stratocaster.glb',
            (gltf) => {
                gltf.scene.traverse((object) => {
                    if (!(object instanceof Mesh)) return;

                    const materials = Array.isArray(object.material)
                        ? object.material
                        : [object.material];

                    const newMaterials = materials.map((original) => {
                        const material = original.clone();

                        if (material instanceof MeshStandardMaterial) {

                            if (materialColors[material.name]) {
                                material.color.set(
                                    materialColors[material.name]
                                );

                                const metallic = metalMaterials.includes(
                                    material.name
                                );

                                material.metalness = metallic ? 0.9 : 0;
                                material.roughness = metallic ? 0.22 : 0.4;
                            }

                            material.envMapIntensity = 1.5;
                        }

                        return material;
                    });

                    object.material = Array.isArray(object.material)
                        ? newMaterials
                        : newMaterials[0];
                });

                model = gltf.scene;
            },
            undefined,
            () => {
                error = true;
            }
        );
    });

    $effect(() => {
        if (!model) return;

        const body = bodyColor;
        const pickguard = pickguardColor;
        const metalness = pickguardMetalness;
        const hardware = hardwareColor;
        const movement = Math.max(0, Math.min(1, tremoloAngle / 30));

        model.traverse((object) => {
            if (!(object instanceof Mesh)) return;

            const materials = Array.isArray(object.material)
                ? object.material
                : [object.material];

            for (const material of materials) {
                if (!(material instanceof MeshStandardMaterial)) continue;

                if (material.name === 'Dark Blue Procedural Paint') {
                    material.color.set(body);
                }

                if (
                    material.name === 'White plastic' &&
                    (
                        object.name === 'Pickguard' ||
                        object.parent?.name === 'Pickguard'
                    )
                ) {
                    material.color.set(pickguard);
                    material.metalness = metalness;
                }

                if (hardwareMaterials.includes(material.name)) {
                    material.color.set(hardware);
                    material.metalness = 0.9;
                    material.roughness = 0.18;
                }
            }

            if (
                object.morphTargetDictionary &&
                object.morphTargetInfluences
            ) {
                const index =
                    object.morphTargetDictionary['TremoloMovement'];

                if (index !== undefined) {
                    object.morphTargetInfluences[index] = movement;
                }
            }
        });
    });
</script>

<div class="relative h-150 w-full">

    {#if error}
        <div class="absolute inset-0 z-20 flex items-center justify-center">
            <p>Das 3D-Modell konnte nicht geladen werden.</p>
        </div>
    {:else if !model}
        <Loading />
    {/if}

    <Canvas renderMode="always">

        <Environment />

        <T.PerspectiveCamera
            makeDefault
            position={[0.08, 0.28, 0.72]}
            fov={45}
        >
            <OrbitControls
                target={[0, 0.23, 0.14]}
                enableZoom={true}
                enableRotate={true}
                enablePan={false}
                enableDamping={true}
            />
        </T.PerspectiveCamera>

        <T.AmbientLight intensity={0.8} />

        <T.HemisphereLight
            color="#ffffff"
            groundColor="#b5b0a5"
            intensity={1.5}
        />

        <T.DirectionalLight
            position={[3, 5, 5]}
            intensity={3}
        />

        <T.DirectionalLight
            position={[-3, 2, 4]}
            intensity={2}
        />

        <T.DirectionalLight
            position={[0, 3, -4]}
            intensity={2}
        />

        {#if model}
            <T is={model} />
        {/if}

    </Canvas>

</div>