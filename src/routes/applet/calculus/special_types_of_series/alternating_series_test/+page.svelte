<script lang="ts">
  // For ease of creating the template applets
  import { AppletObject, LineFragment, Text } from '$lib/template/TemplateAppletObjects';
  import TemplateComponent from '$lib/template/TemplateComponent.svelte';
  import Canvas2D from '$lib/d3/Canvas2D.svelte';
  import { PrimeColor } from '$lib/utils/PrimeColors';
  import { Vector2 } from 'three';
  import { ViewBox } from '$lib/d3/ViewBox';
  import { getLegend } from '$lib/template/ObjectFormulas';
  import type { AxisProps } from '$lib/d3/Axis.svelte';
  import Vector2D from '$lib/d3/Vector2D.svelte';
  import Latex2D from '$lib/d3/Latex2D.svelte';

  let initialViewBox: ViewBox | undefined;

  // (remove if unnecessary)
  initialViewBox = new ViewBox(
    new Vector2(-1 / 25, -1.5), // bottom-left
    new Vector2(0.5 + 1 / 25, 7), // top-right
    0 // margin
  );

  // #####
  // SCALE
  // #####
  // All child components (functions, points, lines, etc.) will auto-scale accordingly.
  // Example: scaleX={2} means 1 unit in world space = 2 display units on the x-axis.
  // Formulas and positions should be written in display (mathematical) space.
  let scaleX = 25;
  let scaleY = 1;

  // ##############
  // APPLET OBJECTS
  // ##############
  function funcBn(n: number): number {
    return Math.pow(n, 2) / (Math.pow(n, 3) + 1);
  }
  const s = (1 / 3) * (1 - Math.log(2) + Math.PI / Math.cosh((Math.sqrt(3) * Math.PI) / 2));
  const N = 100;

  const terms: number[] = [];
  const partialSums: number[] = [0];
  for (let n = 1; n <= N; n++) {
    terms.push(Math.pow(-1, n - 1) * funcBn(n));
    partialSums.push(partialSums[partialSums.length - 1] + Math.pow(-1, n - 1) * funcBn(n));
  }
  partialSums.push(s);

  const appletObjects: AppletObject[] = [];
  // Write 0 and the first bar
  appletObjects.push(
    new Text('0', new Vector2(0, 0), PrimeColor.black, { alignX: 'center', alignY: 'top' }, 1.2)
  );
  appletObjects.push(new LineFragment(new Vector2(0, 0), new Vector2(0, 6), PrimeColor.blue));
  // Write s and the last bar
  appletObjects.push(
    new Text('s', new Vector2(s, 0), PrimeColor.darkGreen, { alignX: 'center', alignY: 'top' }, 1.2)
  );
  appletObjects.push(
    new LineFragment(new Vector2(s, 0), new Vector2(s, 0.25), PrimeColor.darkGreen)
  );
  // Write the first maxN partial sums names on the horizontal axis
  // Add for the first maxN partial sums the vertical bars
  // Add the term labels
  partialSums.forEach((val, ind) => {
    if (1 <= ind && ind < Math.min(partialSums.length - 1, 7)) {
      appletObjects.push(
        new Text(
          's_' + ind,
          new Vector2(val, 0),
          PrimeColor.orange,
          { alignX: 'center', alignY: 'top' },
          1.2
        )
      );
      appletObjects.push(
        new LineFragment(new Vector2(val, 0), new Vector2(val, 7 - ind), PrimeColor.blue)
      );
    } else
    // draw only a short vertical bar for larger partial sums
    {
      appletObjects.push(
        new LineFragment(new Vector2(val, 0), new Vector2(val, 0.25), PrimeColor.blue)
      );
    }
  });

  let axis: AxisProps = {
    showOrigin: false,
    showAxisNumbersX: false,
    showAxisNumbersY: false,
    logarithmicX: false,
    logarithmicY: false,
    skipX: -1,
    skipY: -1,
    showAxisY: false,
    additionalTicksX: partialSums,
    showGridLinesX: false
  };
</script>

<Canvas2D {initialViewBox} legendItems={getLegend(appletObjects)} {axis} {scaleX} {scaleY}>
  <TemplateComponent objects={appletObjects} />
  <!-- Draw the 6 first vectors from s_n-1 to s_n  -->
  {#each partialSums as _val, i (i)}
    {#if i > 0 && i <= 6}
      <Vector2D
        origin={new Vector2(partialSums[i - 1], 7 - i - 0.5)}
        direction={new Vector2(1, 0)}
        length={terms[i - 1]}
        color={PrimeColor.purple}
      />
      {#if Math.pow(-1, i - 1) > 0}
        <Latex2D
          latex={'+b_{' + i + '}'}
          position={new Vector2(partialSums[i - 1] + terms[i - 1] / 2, 7 - i - 0.5)}
          alignX="center"
          alignY="bottom"
          color={PrimeColor.purple}
        />
      {:else}
        <Latex2D
          latex={'-b_{' + i + '}'}
          position={new Vector2(partialSums[i - 1] + terms[i - 1] / 2, 7 - i - 0.5)}
          alignX="center"
          alignY="bottom"
          color={PrimeColor.purple}
        />
      {/if}
    {/if}
  {/each}
</Canvas2D>
