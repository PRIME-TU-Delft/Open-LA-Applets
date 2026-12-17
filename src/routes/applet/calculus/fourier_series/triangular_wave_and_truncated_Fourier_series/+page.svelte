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
  const L = 1;
  function FunctionF(x: number): number {
    if (x < -L) {
      return FunctionF(x + 2 * L);
    } else if (x < 0) {
      return -2 * x;
    } else if (x < L) {
      return 2 * x;
    } else {
      return FunctionF(x - 2 * L);
    }
  }
  function FourierSeriesF(x: number, N: number): number {
    const a0 = 2;
    if (N == 0) {
      return a0 / 2;
    } else {
      let truncatedSum = a0 / 2;
      for (let n = 1; n <= N; n++) {
        let an = (4 * (Math.pow(-1, n) - 1)) / Math.pow(n * Math.PI, 2);
        truncatedSum += an * Math.cos(((n * Math.PI) / L) * x);
        const bn = 0;
        truncatedSum += bn * Math.sin(((n * Math.PI) / L) * x);
      }
      return truncatedSum;
    }
  }
  function FourierSeriesFodd(x: number, N: number): number {
    const a0 = 0;
    if (N == 0) {
      return a0 / 2;
    } else {
      let truncatedSum = a0 / 2;
      for (let n = 1; n <= N; n++) {
        let an = 0;
        truncatedSum += an * Math.cos(((n * Math.PI) / L) * x);
        const bn = (4 * Math.pow(-1, n + 1)) / (n * Math.PI);
        truncatedSum += bn * Math.sin(((n * Math.PI) / L) * x);
      }
      return truncatedSum;
    }
  }

  const baseWidth = 0.12;

  const start = -Math.ceil(30 / L) * L;
  const end = -start;
  const prevent = baseWidth / 100;

  const controls = Controls.addSlider(1, 1, 30, 1, PrimeColor.orange, {
    label: toLatexText('$N=$'),

    valueFn: (v: number) => toLatexText('$' + v.toFixed(0) + '$')
  });

  const N = $derived(controls[0]);

  const appletObjects = $derived.by(() => {
    const appletObjects: AppletObject[] = [];
    for (let i = start; i < end; i = i + 2 * L) {
      appletObjects.push(
        new FunctionFragment(FunctionF, PrimeColor.blue, {
          domain: { xMin: i - L + prevent, xMax: i + L - prevent },
          width: baseWidth
        })
      );
    }
    appletObjects.push(
      new FunctionFragment((x: number) => FourierSeriesF(x, N), PrimeColor.orange, {
        width: 0.1,
        stepSize: 0.01
      })
    );
    appletObjects.push(
      new FunctionFragment((x: number) => FourierSeriesFodd(x, N), PrimeColor.green, {
        width: 0.1,
        stepSize: 0.01,
        isDashed: true
      })
    );
    return appletObjects;
  });

  const legendItems: LegendItem[] = [
    new LegendItem('f_{\\text{even}}(x)', PrimeColor.blue),
    new LegendItem(
      toLatexText('Truncated Fourier series of $f_{\\text{even}}(x)$'),
      PrimeColor.orange
    ),
    new LegendItem(
      toLatexText('Truncated Fourier series of $f_{\\text{odd}}(x)$'),
      PrimeColor.green,
      undefined,
      'dashed'
    )
  ];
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
