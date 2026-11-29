<script lang="ts">
  // For ease of creating the template applets
  import { AppletObject, FunctionFragment, Point, Text } from '$lib/template/TemplateAppletObjects';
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
    new Vector2(20, 7), // top-right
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
    showAxisNumbersY: false,
    logarithmicX: false,
    logarithmicY: false,
    skipX: 0,
    skipY: 0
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
  const func1 = (x: number) => 5 / (Math.pow(2, x) - 1);
  const func2 = (x: number) => 5 / Math.pow(2, x);

  const appletObjects: AppletObject[] = [
    new FunctionFragment(func1, PrimeColor.grey, {
      domain: { xMin: -30, xMax: 30 },
      width: 0.05,
      isDashed: true
    }),
    new FunctionFragment(func2, PrimeColor.grey, {
      domain: { xMin: -30, xMax: 30 },
      width: 0.05,
      isDashed: true
    })
  ];
  for (let i = 1; i < 31; i++) {
    if (i < 2) {
      appletObjects.push(
        new Point(new Vector2(i, func1(i)), PrimeColor.orange, {
          shape: 'square',
          radius: 0.14,
          legendText: 'a_n=\\dfrac{1}{2^n-1}'
        })
      );
      appletObjects.push(
        new Point(new Vector2(i, func2(i)), PrimeColor.blue, {
          shape: 'circle',
          radius: 0.12,
          legendText: 'b_n=\\dfrac{1}{2^n}'
        })
      );
    } else {
      appletObjects.push(
        new Point(new Vector2(i, func1(i)), PrimeColor.orange, { shape: 'square', radius: 0.15 })
      );
      appletObjects.push(
        new Point(new Vector2(i, func2(i)), PrimeColor.blue, { shape: 'circle', radius: 0.12 })
      );
    }
  }
  for (let y = -30; y < 31; y++) {
    if (y != 0) {
      appletObjects.push(
        new Text(
          (y / 5).toFixed(1),
          new Vector2(-0.25, y),
          PrimeColor.black,
          { alignX: 'right', alignY: 'center' },
          1.3
        )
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
  labels={{ xLabel: 'n' }}
>
  <TemplateComponent objects={appletObjects} />
</Canvas2D>
