<script lang="ts">
  // For ease of creating the template applets
  import { AppletObject, FunctionFragment } from '$lib/template/TemplateAppletObjects';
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
    new Vector2(-5, -2), // bottom-left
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
  function FunctionF(x: number): number {
    if (x < -2) {
      return FunctionF(x + 4);
    } else if (x < 0) {
      return 0;
    } else if (x <= 2) {
      return x;
    } else {
      return FunctionF(x - 4);
    }
  }
  function FourierSeriesF(x: number, N: number): number {
    const a0 = 1;
    if (N == 0) {
      return a0 / 2;
    } else {
      let truncatedSum = a0 / 2;
      for (let n = 1; n <= N; n++) {
        let an = 0;
        if (n % 2 != 0) {
          an = -4 / Math.pow(n * Math.PI, 2);
        }
        truncatedSum += an * Math.cos(((n * Math.PI) / 2) * x);
        const bn = (2 * Math.pow(-1, n + 1)) / (n * Math.PI);
        truncatedSum += bn * Math.sin(((n * Math.PI) / 2) * x);
      }
      return truncatedSum;
    }
  }

  const baseWidth = 0.12;

  const start = -30;
  const end = 30;
  const prevent = baseWidth / 2;

  const controls = Controls.addSlider(5, 1, 50, 1, PrimeColor.orange, {
    label: toLatexText('$N=$'),

    valueFn: (v: number) => toLatexText('$' + v.toFixed(0) + '$')
  });

  const N = $derived(controls[0]);

  const appletObjects = $derived.by(() => {
    const appletObjects: AppletObject[] = [];
    for (let i = start; i < end; i = i + 4) {
      appletObjects.push(
        new FunctionFragment(FunctionF, PrimeColor.blue, {
          domain: { xMin: i + prevent, xMax: i + 4 - prevent },
          width: baseWidth
        })
          .addIncludedPoints(new Vector2(i, 0), undefined, 1.5 * baseWidth)
          .addGaps(new Vector2(i + 4, 2), undefined, 1.5 * baseWidth)
      );
    }
    appletObjects.push(
      new FunctionFragment((x: number) => FourierSeriesF(x, N), PrimeColor.orange, {
        width: 0.1,
        stepSize: 0.01
      })
    );
    return appletObjects;
  });

  const legendItems: LegendItem[] = [
    new LegendItem('f(x)', PrimeColor.blue),
    new LegendItem(toLatexText('Truncated Fourier series'), PrimeColor.orange)
  ];
</script>

<Canvas2D
  {controls}
  {legendItems}
  legendFormulaPosition="top-right"
  {initialViewBox}
  labels={{ xLabel: xAxisLabel ?? undefined, yLabel: yAxisLabel ?? undefined }}
  {axis}
  {scaleX}
  {scaleY}
>
  <TemplateComponent objects={appletObjects} />
</Canvas2D>
