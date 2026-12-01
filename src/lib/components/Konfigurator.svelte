<script>
    import { Canvas, T } from '@threlte/core';
    import { OrbitControls } from '@threlte/extras';

    let {
        bodyColor = '#a63232',
        pickguardColor = '#f5f3ed',
        pickguardMetalness = 0,
        hardwareColor = '#c0c0c0',
        tremoloAngle = 0
    } = $props();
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

        <T.Mesh position={[0, 0, 1.05]}>
            <T.BoxGeometry args={[1.5, 1.5, 0.1]} />
            <T.MeshStandardMaterial
                color={pickguardColor}
                metalness={pickguardMetalness}
                roughness={0.4}
            />
        </T.Mesh>

        <T.Mesh position={[0, -0.4, 1.2]}>
            <T.BoxGeometry args={[0.9, 0.3, 0.2]} />
            <T.MeshStandardMaterial
                color={hardwareColor}
                metalness={0.7}
                roughness={0.3}
            />
        </T.Mesh>

        <T.Group
            position={[0.4, -0.4, 1.35]}
            rotation={[0, 0, tremoloAngle * Math.PI / 180]}
        >
            <T.Mesh position={[0, 0.5, 0]}>
                <T.CylinderGeometry args={[0.04, 0.04, 1, 16]} />
                <T.MeshStandardMaterial
                    color={hardwareColor}
                    metalness={0.7}
                    roughness={0.3}
                />
            </T.Mesh>
        </T.Group>

    </Canvas>
</div>