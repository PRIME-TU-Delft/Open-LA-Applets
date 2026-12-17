<script lang="ts" module>
  export type PolarSurface3DProps = {
    func: (r: number, theta: number) => number;
    rRange?: [number, number];
    thetaRange?: [number, number];

    /** A single number for both axes, or `[rResolution, thetaResolution]`. */
    resolution?: number | [number, number];

    color?: string;
    opacity?: number;
    wireframe?: boolean;
    surface?: boolean;
    wireColor?: string;
  };
</script>

<script lang="ts">
  import { T } from '@threlte/core';
  import { PrimeColor } from '$lib/utils/PrimeColors';
  import { BufferAttribute, BufferGeometry, DoubleSide } from 'three';

  let {
    func,
    rRange = [0, 5],
    thetaRange = [0, 2 * Math.PI],
    resolution = 40,
    color = PrimeColor.blue,
    opacity = 0.7,
    wireframe = false,
    surface = wireframe ? false : true,
    wireColor = color
  }: PolarSurface3DProps = $props();

  // The grid has `nR` cells along r and `nT` along theta. Each cell is a polar rectangle
  // [r_i, r_i+1] x [theta_j, theta_j+1], split into two triangles.
  // A full-turn sector with rRange[0] = 0 is a disk; an annulus needs a partial thetaRange.
  const geometry = $derived.by(() => {
    const [r0, r1] = rRange;
    const [t0, t1] = thetaRange;
    const [nR, nT] = Array.isArray(resolution) ? resolution : [resolution, resolution];
    const stride = nT + 1;

    const vertices: number[] = [];
    for (let i = 0; i <= nR; i++) {
      const r = r0 + ((r1 - r0) * i) / nR;
      for (let j = 0; j <= nT; j++) {
        const theta = t0 + ((t1 - t0) * j) / nT;
        vertices.push(r * Math.cos(theta), r * Math.sin(theta), func(r, theta));
      }
    }

    const indices: number[] = [];
    for (let i = 0; i < nR; i++) {
      for (let j = 0; j < nT; j++) {
        const a = i * stride + j;
        const b = (i + 1) * stride + j;
        indices.push(a, b, a + 1, b, b + 1, a + 1);
      }
    }

    const geom = new BufferGeometry();
    geom.setAttribute('position', new BufferAttribute(new Float32Array(vertices), 3));
    geom.setIndex(indices);
    geom.computeVertexNormals();

    return geom;
  });
</script>

{#if surface}
  <T.Mesh {geometry} rotation={[(Math.PI / 2) * -1, 0, (Math.PI / 2) * -1]}>
    <T.MeshBasicMaterial {color} transparent={opacity < 1} {opacity} side={DoubleSide} />
  </T.Mesh>
{/if}

{#if wireframe}
  <T.Mesh {geometry} rotation={[(Math.PI / 2) * -1, 0, (Math.PI / 2) * -1]}>
    <T.MeshBasicMaterial color={wireColor} {wireframe} />
  </T.Mesh>
{/if}
