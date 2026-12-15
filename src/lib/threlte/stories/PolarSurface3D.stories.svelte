<script module>
  import { PrimeColor } from '$lib/utils/PrimeColors';
  import { defineMeta } from '@storybook/addon-svelte-csf';
  import PolarSurface3D from '../PolarSurface3D.svelte';

  const { Story } = defineMeta({
    title: '3D Components/PolarSurface3D',
    component: PolarSurface3D
  });
</script>

<script lang="ts">
  import Axis3D from '../Axis3D.svelte';
  import Canvas3D from '../Canvas3D.svelte';
  import { type PolarSurface3DProps } from '../PolarSurface3D.svelte';
</script>

{#snippet template(args: PolarSurface3DProps)}
  <div class="h-[300px] overflow-hidden rounded-lg">
    <Canvas3D>
      <PolarSurface3D {...args} />
      <Axis3D hideOrigin />
    </Canvas3D>
  </div>
{/snippet}

<!-- This story showcases the default appearance of the PolarSurface3D component: a full disk of radius 5. -->
<Story
  name="Default"
  args={{
    func: (r, theta) => r * Math.cos(2 * theta)
  }}
  {template}
/>

<!-- This story showcases the PolarSurface3D component on a polar sector, with wireframe and surface. -->
<Story
  name="Polar sector"
  args={{
    func: (r, theta) => -r * Math.sin(theta) + 3,
    color: PrimeColor.raspberry,
    wireframe: true,
    surface: true,
    resolution: 100,
    wireColor: PrimeColor.black,
    rRange: [1, 4],
    thetaRange: [0, Math.PI / 2]
  }}
  {template}
/>
