<script lang="ts">
  // For ease of creating the template applets
  import {
    AppletObject,
    FunctionFragment,
    Polygon,
    Text
  } from '$lib/template/TemplateAppletObjects';
  import TemplateComponent from '$lib/template/TemplateComponent.svelte';
  import Canvas2D from '$lib/d3/Canvas2D.svelte';
  import { PrimeColor } from '$lib/utils/PrimeColors';
  import { Vector2 } from 'three';
  import { ViewBox } from '$lib/d3/ViewBox';
  import { getLegend } from '$lib/template/ObjectFormulas';
  import { toLatexText } from '$lib/utils/FormatString';
  import type { AxisProps } from '$lib/d3/Axis.svelte';
  import { Controls } from '$lib/controls/Controls';
  import FillBetweenFunctions2D from '$lib/d3/FillBetweenFunctions2D.svelte';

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
    new Vector2(0 - 0.15, -0.6), // bottom-left
    new Vector2(0.5 + 0.15, 1.3), // top-right
    0 // margin
  );

  // ####
  // AXIS
  // ####
  // here are the default settings for axis, you can change them

  // (remove if unnecessary)
  axis = {
    showOrigin: true,
    showAxisNumbersX: false,
    showAxisNumbersY: true,
    logarithmicX: false,
    logarithmicY: false,
    skipX: -1,
    skipY: 0,
    additionalTicksX: [0.125, 0.25, 0.375, 0.5]
  };

  // #####
  // SCALE
  // #####
  // All child components (functions, points, lines, etc.) will auto-scale accordingly.
  // Example: scaleX={2} means 1 unit in world space = 2 display units on the x-axis.
  // Formulas and positions should be written in display (mathematical) space.
  let scaleX = 10;
  let scaleY = 4;

  // ###########
  // AXIS LABELS
  // ###########

  // (remove if unnecessary)
  xAxisLabel = 'x';
  yAxisLabel = 'y';

  // ##############
  // APPLET OBJECTS
  // ##############

  const controls = Controls.addSlider(1, 0, 10, 0.1, PrimeColor.purple, {
    label: toLatexText('$a=$'),
    valueFn: (v: number) => toLatexText(v.toFixed(1).replace('.0', ''))
  }).addToggle(
    false,
    toLatexText('$f(x)=\\dfrac{\\sin^a(x)}{\\sin^a(x)+\\cos^a(x)}$'),
    PrimeColor.black,
    {
      isSwitch: true,
      switchRightSide: toLatexText('$\\dfrac{\\cos^a(x)}{\\sin^a(x)+\\cos^a(x)}$')
    }
  );

  function PlotFunction(x: number, a: number, flag: boolean): number {
    const cos = Math.pow(Math.cos(x), a);
    const sin = Math.pow(Math.sin(x), a);
    if (flag) {
      return cos / (sin + cos);
    }
    return sin / (sin + cos);
  }

  const appletObjects: AppletObject[] = $derived.by(() => {
    const appletObjects: AppletObject[] = [];
    appletObjects.push(
      new FunctionFragment(
        (x: number) => PlotFunction(Math.PI * x, controls[0], controls[1]),
        PrimeColor.black,
        {
          domain: { xMin: 0, xMax: 0.5 },
          width: 0.08,
          stepSize: 0.001,
          shape: 'square',
          integral: {
            xLeft: 0,
            xRight: 0,
            legendText: '\\int_{0}^{\\tfrac12\\pi}f(x)\\,dx',
            color: PrimeColor.darkGreen,
            opacity: 0.7
          }
        }
      )
    );
    appletObjects.push(
      new Polygon(
        [new Vector2(0, 0), new Vector2(0.5, 0), new Vector2(0.5, 1), new Vector2(0, 1)],
        PrimeColor.orange
      )
    );
    appletObjects.push(
      new Text(
        '\\tfrac{1}{8}\\pi',
        new Vector2(0.125, -0.02),
        PrimeColor.black,
        { alignX: 'center', alignY: 'top' },
        1.3
      )
    );
    appletObjects.push(
      new Text(
        '\\tfrac{1}{4}\\pi',
        new Vector2(0.25, -0.02),
        PrimeColor.black,
        { alignX: 'center', alignY: 'top' },
        1.3
      )
    );
    appletObjects.push(
      new Text(
        '\\tfrac{3}{8}\\pi',
        new Vector2(0.375, -0.02),
        PrimeColor.black,
        { alignX: 'center', alignY: 'top' },
        1.3
      )
    );

    appletObjects.push(
      new Text(
        '\\tfrac{1}{2}\\pi',
        new Vector2(0.5, -0.02),
        PrimeColor.black,
        { alignX: 'center', alignY: 'top' },
        1.3
      )
    );
    return appletObjects;
  });
</script>

<Canvas2D
  {controls}
  {initialViewBox}
  legendItems={getLegend(appletObjects)}
  labels={{ xLabel: xAxisLabel ?? undefined, yLabel: yAxisLabel ?? undefined }}
  {axis}
  {scaleX}
  {scaleY}
>
  <FillBetweenFunctions2D
    func1={(_x: number) => 0}
    func2={(x: number) => PlotFunction(Math.PI * x, controls[0], controls[1])}
    color1={PrimeColor.black + PrimeColor.opacity(0)}
    color2={PrimeColor.black + PrimeColor.opacity(0)}
    width={0.05}
    xMin={0}
    xMax={0.5}
    integral={{
      xLeft: 0,
      xRight: 0.5,
      fillStyle: 'full',
      color: PrimeColor.darkGreen,
      opacity: 0.7
    }}
  />
  <FillBetweenFunctions2D
    func1={(_x: number) => 1}
    func2={(x: number) => PlotFunction(Math.PI * x, controls[0], controls[1])}
    color1={PrimeColor.black + PrimeColor.opacity(0)}
    color2={PrimeColor.black + PrimeColor.opacity(0)}
    width={0.05}
    xMin={0}
    xMax={0.5}
    integral={{
      xLeft: 0,
      xRight: 0.5,
      fillStyle: 'dashed',
      color: PrimeColor.darkGreen,
      opacity: 1
    }}
  />
  <TemplateComponent objects={appletObjects} />
</Canvas2D>
