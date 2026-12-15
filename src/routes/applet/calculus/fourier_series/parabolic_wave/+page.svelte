<script lang="ts">
  // For ease of creating the template applets
  import { AppletObject, FunctionFragment, Point } from '$lib/template/TemplateAppletObjects';
  import TemplateComponent from '$lib/template/TemplateComponent.svelte';
  import { PrimeColor } from '$lib/utils/PrimeColors';
  import { Vector2 } from 'three';
  import { ViewBox } from '$lib/d3/ViewBox';
  import type { AxisProps } from '$lib/d3/Axis.svelte';
  import { LegendItem } from '$lib/utils/Legend';
  import Canvas2D from '$lib/d3/Canvas2D.svelte';
  import { Controls } from '$lib/controls/Controls';
  import { toLatexText } from '$lib/utils/FormatString';

  let initialViewBox: ViewBox | undefined;
  let xAxisLabel: string | undefined;
  let yAxisLabel: string | undefined;
  let axis: AxisProps | undefined;

  // ########################
  // TUTORIAL / DOCUMENTATION
  // ########################
  // https://docs.openla.ewi.tudelft.nl/?path=/docs/tutorials-tutorial-template--docs
  // on this page you can find documentation for the template objects and a tutorial on using them

  // ###############
  // CAMERA SETTINGS
  // ###############

  // (remove if unnecessary)
  initialViewBox = new ViewBox(
    new Vector2(-5, -3), // bottom-left
    new Vector2(5, 4), // top-right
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
  let scaleX = 2;
  let scaleY = 2;

  // ###########
  // AXIS LABELS
  // ###########

  // (remove if unnecessary)
  xAxisLabel = 'x';
  yAxisLabel = 'y';

  // ##############
  // APPLET OBJECTS
  // ##############
  const controls = Controls.addToggle(false, toLatexText('Extension $A$'), PrimeColor.orange, {
    isSwitch: true,
    switchRightSide: toLatexText('Extension $B$'),
    switchRightSideColor: PrimeColor.purple
  });

  const L = 2;
  function FunctionF(x: number): number {
    return -1 + 2 * x * (2 - x);
  }
  function FunctionEven(x: number): number {
    if (x < -L) {
      return FunctionEven(x + 2 * L);
    } else if (x < 0) {
      return FunctionF(-x);
    } else if (x <= L) {
      return FunctionF(x);
    } else {
      return FunctionEven(x - 2 * L);
    }
  }

  function FunctionOdd(x: number): number {
    if (x < -L) {
      return FunctionOdd(x + 2 * L);
    } else if (x < 0) {
      return -FunctionF(-x);
    } else if (x == 0) {
      return 0;
    } else if (x <= L) {
      return FunctionF(x);
    } else {
      return FunctionOdd(x - 2 * L);
    }
  }

  const baseWidth = 0.12;

  const start = -Math.ceil(30 / L) * L;
  const end = -start;
  const prevent = baseWidth / 100;

  const appletObjects: AppletObject[] = $derived.by(() => {
    const appletObjects: AppletObject[] = [];
    for (let i = start; i < end; i = i + 2 * L) {
      appletObjects.push(
        new FunctionFragment(
          controls[0] ? FunctionOdd : FunctionEven,
          controls[0] ? PrimeColor.purple : PrimeColor.orange,
          {
            domain: { xMin: i - L + prevent, xMax: i - prevent },
            width: baseWidth
          }
        )
      );
      appletObjects.push(
        new FunctionFragment(
          controls[0] ? FunctionOdd : FunctionEven,
          controls[0] ? PrimeColor.purple : PrimeColor.orange,
          {
            domain: { xMin: i + prevent, xMax: i + L - prevent },
            width: baseWidth
          }
        )
      );
      if (controls[0]) {
        appletObjects.push(
          new Point(new Vector2(i, 1), PrimeColor.purple, { radius: 1.5 * baseWidth })
        );
        appletObjects.push(
          new Point(new Vector2(i + L, -1), PrimeColor.purple, { radius: 1.5 * baseWidth })
        );
        appletObjects.push(
          new Point(new Vector2(i, -1), PrimeColor.purple, { radius: 1.5 * baseWidth })
        );
        appletObjects.push(
          new Point(new Vector2(i, -1), PrimeColor.white, { radius: 1.1 * baseWidth })
        );
        appletObjects.push(
          new Point(new Vector2(i + L, 1), PrimeColor.purple, { radius: 1.5 * baseWidth })
        );
        appletObjects.push(
          new Point(new Vector2(i + L, 1), PrimeColor.white, { radius: 1.1 * baseWidth })
        );
      }
    }
    return appletObjects;
  });

  const legendItems: LegendItem[] = $derived([
    new LegendItem(
      toLatexText('Periodic extension $\\$1$'),
      controls[0] ? PrimeColor.purple : PrimeColor.orange
    ).addAutoParam(controls[0] ? 'B' : 'A', controls[0] ? PrimeColor.purple : PrimeColor.orange)
  ]);
</script>

<Canvas2D
  {controls}
  {legendItems}
  legendFormulaPosition="top-left"
  {initialViewBox}
  labels={{ xLabel: xAxisLabel ?? undefined, yLabel: yAxisLabel ?? undefined }}
  {axis}
  {scaleX}
  {scaleY}
>
  <TemplateComponent objects={appletObjects} />
</Canvas2D>
