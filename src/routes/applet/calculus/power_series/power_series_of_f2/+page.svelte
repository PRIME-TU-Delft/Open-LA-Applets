<script lang="ts">
  // For ease of creating the template applets
  import { AppletObject, FunctionFragment } from '$lib/template/TemplateAppletObjects';
  import TemplateComponent from '$lib/template/TemplateComponent.svelte';
  import Canvas2D from '$lib/d3/Canvas2D.svelte';
  import { PrimeColor } from '$lib/utils/PrimeColors';
  import { Vector2 } from 'three';
  import { ViewBox } from '$lib/d3/ViewBox';
  import { getLegend } from '$lib/template/ObjectFormulas';
  import type { AxisProps } from '$lib/d3/Axis.svelte';
  import { LegendItem } from '$lib/utils/Legend';
  import ExplicitFunction2D from '$lib/d3/ExplicitFunction2D.svelte';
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
  // choose one or none of the options below - if both are specified, view box will be used

  // (remove if unnecessary)
  initialViewBox = new ViewBox(
    new Vector2(-12.5, -2.5), // bottom-left
    new Vector2(5, 3.5), // top-right
    0.25 // margin
  );

  // ####
  // AXIS
  // ####
  // here are the default settings for axis, you can change them

  // (remove if unnecessary)
  axis = {
    showOrigin: true,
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
  let scaleY = 1;

  // ###########
  // AXIS LABELS
  // ###########

  // (remove if unnecessary)
  xAxisLabel = 'x';
  yAxisLabel = 'y';

  // ##############
  // APPLET OBJECTS
  // ##############
  const func = (x: number) => Math.pow(5 + x, -1);
  function funcS(x: number, n: number): number {
    let value = 0;
    for (let k = 0; k <= n; k++) {
      value += Math.pow(-1, k) * Math.pow(x + 4, k);
    }
    return value;
  }
  function funcT(x: number, n: number): number {
    let value = 0;
    for (let k = 0; k <= n; k++) {
      value += Math.pow(-1, k) * Math.pow(x, k) * Math.pow(5, -(k + 1));
    }
    return value;
  }
  const appletObjects: AppletObject[] = [
    new FunctionFragment(func, PrimeColor.blue, {
      legendText: 'f(x)=\\dfrac{1}{5+x}',
      width: 0.16
    })
  ];

  const controls = Controls.addSlider(3, 3, 20, 1, PrimeColor.pink, {
    label: toLatexText('$N=$'),
    valueFn: (v: number) => toLatexText(v.toFixed(0))
  });

  const LegendTs = $derived.by(() => {
    const textS = 's_{\\$1}=\\sum_{n=0}^{\\$1}(-1)^n(x+4)^n';
    const legendS = new LegendItem(textS, PrimeColor.orange, 'square').addAutoParam(
      controls[0].toFixed(0),
      PrimeColor.pink
    );
    const textT = 't_{\\$1}=\\sum_{n=0}^{\\$1}\\dfrac{(-1)^n}{5^{n+1}}x^n';
    const legendT = new LegendItem(textT, PrimeColor.darkGreen, 'triangle').addAutoParam(
      controls[0].toFixed(0),
      PrimeColor.pink
    );
    return [legendS, legendT];
  });
</script>

<Canvas2D
  {controls}
  {initialViewBox}
  legendItems={[...getLegend(appletObjects), ...LegendTs]}
  labels={{ xLabel: xAxisLabel ?? undefined, yLabel: yAxisLabel ?? undefined }}
  {axis}
  {scaleX}
  {scaleY}
  legendFormulaPosition="top-left"
>
  <TemplateComponent objects={appletObjects} />
  {@const n = controls[0]}
  <ExplicitFunction2D func={(x: number) => funcS(x, n)} color={PrimeColor.orange} width={0.1} />
  <ExplicitFunction2D func={(x: number) => funcT(x, n)} color={PrimeColor.darkGreen} width={0.1} />
</Canvas2D>
