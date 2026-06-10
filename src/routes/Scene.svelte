<script lang="ts">
    import { T } from '@threlte/core'
</script>

<T.Mesh position={[0, 0, 0]} scale={[1, 1, 1]} rotation={[0, Math.PI / 2, ,0]}>
    <T.BoxGeometry args={[3, 3, 3]} />
    <T.MeshBasicMaterial color="red"/>
</T.Mesh>