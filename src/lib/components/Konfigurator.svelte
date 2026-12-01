<script>
    import { Canvas, T } from '@threlte/core';
    import { OrbitControls } from '@threlte/extras';

    let { bodyColor = '#a63232' } = $props();
</script>

<div class="h-[600px] w-full">
    <Canvas>

        <T.PerspectiveCamera
            makeDefault
            position={[4, 3, 5]}
            fov={45}
        >
            <OrbitControls
                enableZoom={true}
                enableRotate={true}
                enablePan={false}
            />
        </T.PerspectiveCamera>

        <T.AmbientLight intensity={1.5} />

        <T.DirectionalLight
            position={[5, 5, 5]}
            intensity={3}
        />

        <T.Mesh>
            <T.BoxGeometry args={[2, 2, 2]} />
            <T.MeshStandardMaterial color={bodyColor} />
        </T.Mesh>

    </Canvas>
</div>