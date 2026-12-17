<script lang="ts">
  // For ease of creating the template applets
  import Canvas3D from '$lib/threlte/Canvas3D.svelte';
  import { PrimeColor } from '$lib/utils/PrimeColors';
  import { MathVector3 } from '$lib/utils/MathVector';
  import besselj1 from '@stdlib/math-base-special-besselj1';
  import PolarSurface3D from '$lib/threlte/PolarSurface3D.svelte';
  import { Controls } from '$lib/controls/Controls';

  let enablePan: boolean;

  // ##############
  // APPLET OBJECTS
  // ##############

  const Radius = 8;
  const Amplitude = 5;
  const alpha12 = 7.0156;
  const Period = (2 * Math.PI) / alpha12;
  function VerticalDisplacement(t: number, r: number, theta: number): number {
    return Amplitude * besselj1((alpha12 * r) / Radius) * Math.cos(theta) * Math.cos(alpha12 * t);
  }

  // Set viewbox information
  const viewBoxSize: [number, number, number] = [2 * Radius, 2 * Radius, 2 * Amplitude];
  const viewBoxCenter = new MathVector3(0, 0, 0);
  const azimuth = (60 / 180) * Math.PI;
  const elevation = (25 / 180) * Math.PI;
  enablePan = false;

  // Sliders

  const controls = Controls.addSlider(0, 0, 3 - 0.01, 0.01, PrimeColor.black, {
    animationStep: 2,
    loop: true,
    autoPlay: true
  });
</script>

<Canvas3D {enablePan} {controls} {viewBoxSize} {viewBoxCenter} {azimuth} {elevation}>
  {@const t = controls[0] * Period}
  <PolarSurface3D
    func={(r: number, theta: number) => VerticalDisplacement(t, r, theta)}
    rRange={[0, Radius]}
    wireframe={true}
    surface={true}
    resolution={[10, 100]}
    color={PrimeColor.yellow}
    wireColor={PrimeColor.orange}
  />
</Canvas3D>
