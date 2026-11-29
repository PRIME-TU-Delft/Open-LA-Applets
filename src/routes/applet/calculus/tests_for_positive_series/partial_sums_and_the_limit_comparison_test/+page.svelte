<script lang="ts">
  // For ease of creating the template applets
  import { AppletObject, Point } from '$lib/template/TemplateAppletObjects';
  import TemplateComponent from '$lib/template/TemplateComponent.svelte';
  import Canvas2D from '$lib/d3/Canvas2D.svelte';
  import { PrimeColor } from '$lib/utils/PrimeColors';
  import { Vector2 } from 'three';
  import { ViewBox } from '$lib/d3/ViewBox';
  import { getLegend } from '$lib/template/ObjectFormulas';
  import type { AxisProps } from '$lib/d3/Axis.svelte';

  let initialViewBox: ViewBox | undefined;
  let axis: AxisProps | undefined;

  // ########################
  // TUTORIAL / DOCUMENTATION
  // ########################
  // https://docs.openla.ewi.tudelft.nl/?path=/docs/tutorials-tutorial-template--docs
  // on this page you can find documentation for the template objects and a tutorial on using them

  // ###############
  // CAMERA SETTINGS
  // ###############
  // choose one or none of the options below - if both are specified, view box will be used

  // (remove if unnecessary)
  initialViewBox = new ViewBox(
    new Vector2(-1.5, -1), // bottom-left
    new Vector2(30, 15), // top-right
    0.5 // margin
  );

  // ####
  // AXIS
  // ####
  // here are the default settings for axis, you can change them

  // (remove if unnecessary)
  axis = {
    showOrigin: false,
    showAxisNumbersX: true,
    showAxisNumbersY: true,
    logarithmicX: false,
    logarithmicY: false,
    skipX: 1,
    skipY: 1
  };

  // #####
  // SCALE
  // #####
  // All child components (functions, points, lines, etc.) will auto-scale accordingly.
  // Example: scaleX={2} means 1 unit in world space = 2 display units on the x-axis.
  // Formulas and positions should be written in display (mathematical) space.
  let scaleX = 1;
  let scaleY = 1;

  // ##############
  // APPLET OBJECTS
  // ##############
  const func1 = (x: number) => 1 / (1 + Math.sqrt(x));
  const func2 = (x: number) => 1 / Math.sqrt(x);
  let cumSum1 = [func1(1)];
  let cumSum2 = [func2(1)];
  for (let n = 2; n < 31; n++) {
    cumSum1.push(cumSum1[cumSum1.length - 1] + func1(n));
    cumSum2.push(cumSum2[cumSum2.length - 1] + func2(n));
  }

  const appletObjects: AppletObject[] = [];
  for (let i = 1; i < cumSum1.length; i++) {
    if (i < 2) {
      appletObjects.push(
        new Point(new Vector2(i, cumSum1[i]), PrimeColor.orange, {
          shape: 'square',
          radius: 0.15,
          legendText: '\\sum_{n=1}^{N}a_n=\\sum_{n=1}^{N}\\dfrac{1}{1+\\sqrt{n}}'
        })
      );
      appletObjects.push(
        new Point(new Vector2(i, cumSum2[i]), PrimeColor.blue, {
          shape: 'circle',
          radius: 0.15,
          legendText: '\\sum_{n=1}^{N}b_n=\\sum_{n=1}^{N}\\dfrac{1}{1\\sqrt{n}}'
        })
      );
    } else {
      appletObjects.push(
        new Point(new Vector2(i, cumSum1[i]), PrimeColor.orange, { shape: 'square', radius: 0.15 })
      );
      appletObjects.push(
        new Point(new Vector2(i, cumSum2[i]), PrimeColor.blue, { shape: 'circle', radius: 0.15 })
      );
    }
  }
</script>

<Canvas2D
  {initialViewBox}
  legendItems={getLegend(appletObjects)}
  {axis}
  {scaleX}
  {scaleY}
  labels={{ xLabel: 'N' }}
  legendFormulaPosition="top-center"
>
  <TemplateComponent objects={appletObjects} />
</Canvas2D>
