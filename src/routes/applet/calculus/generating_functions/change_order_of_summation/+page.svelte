<script lang="ts">
  // For ease of creating the template applets
  import {
    AppletObject,
    FunctionFragment,
    LineFragment,
    Point,
    Text
  } from '$lib/template/TemplateAppletObjects';
  import TemplateComponent from '$lib/template/TemplateComponent.svelte';
  import Canvas2D from '$lib/d3/Canvas2D.svelte';
  import { PrimeColor } from '$lib/utils/PrimeColors';
  import { Vector2 } from 'three';
  import { ViewBox } from '$lib/d3/ViewBox';
  import { toLatexText } from '$lib/utils/FormatString';
  import type { AxisProps } from '$lib/d3/Axis.svelte';
  import { Controls } from '$lib/controls/Controls';
  import { getLegend } from '$lib/template/ObjectFormulas';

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
    new Vector2(-1, -10), // bottom-left
    new Vector2(20, 20), // top-right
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
    showAxisNumbersY: false,
    logarithmicX: false,
    logarithmicY: false,
    skipX: 0,
    skipY: 0,
    additionalTicksX: [1],
    additionalTicksY: [1]
  };

  // #####
  // SCALE
  // #####
  // All child components (functions, points, lines, etc.) will auto-scale accordingly.
  // Example: scaleX={2} means 1 unit in world space = 2 display units on the x-axis.
  // Formulas and positions should be written in display (mathematical) space.
  let scaleX = 1 / 2;
  let scaleY = 1 / 2;

  // ###########
  // AXIS LABELS
  // ###########

  // (remove if unnecessary)
  xAxisLabel = 'n';
  yAxisLabel = 'k';

  // ##############
  // APPLET OBJECTS
  // ##############
  const controls = Controls.addToggle(
    false,
    toLatexText('$\\displaystyle\\sum_{n=1}^{\\infty}\\sum_{k=1}^{n}$'),
    PrimeColor.black,
    {
      isSwitch: true,
      switchRightSide: toLatexText('$\\displaystyle\\sum_{k=1}^{\\infty}\\sum_{n=k}^{\\infty}$')
    }
  );
  const appletObjects: AppletObject[] = $derived.by(() => {
    const appletObjects: AppletObject[] = [
      new Text(
        '1',
        new Vector2(1, 0),
        PrimeColor.black,
        {
          alignX: 'center',
          alignY: 'top'
        },
        1.3
      ),
      new Text(
        '1',
        new Vector2(-0.5, 1),
        PrimeColor.black,
        {
          alignX: 'right',
          alignY: 'center'
        },
        1.3
      ),
      new FunctionFragment('x', PrimeColor.blue, {
        domain: { xMin: 1, xMax: 30 / scaleX },
        width: 0.08,
        legendText: 'k=n'
      })
    ];
    for (let n = 1; n <= 30 / scaleX; n++) {
      if (!controls[0]) {
        appletObjects.push(
          new LineFragment(new Vector2(n, 1), new Vector2(n, n), PrimeColor.black, { width: 0.05 })
        );
      } else {
        appletObjects.push(
          new LineFragment(new Vector2(n, n), new Vector2(30 / scaleX, n), PrimeColor.black, {
            width: 0.05
          })
        );
      }
      for (let k = 1; k <= n; k++) {
        if (k === 1 && n === 1) {
          appletObjects.push(
            new Point(new Vector2(n, k), PrimeColor.orange, {
              shape: 'circle',
              legendText: '(n,k)',
              radius: 0.06
            })
          );
        } else {
          appletObjects.push(
            new Point(new Vector2(n, k), PrimeColor.orange, { shape: 'circle', radius: 0.06 })
          );
        }
      }
    }
    return appletObjects;
  });
</script>

<Canvas2D
  {controls}
  {initialViewBox}
  legendItems={getLegend(appletObjects)}
  labels={{
    xLabel: xAxisLabel ?? undefined,
    yLabel: yAxisLabel ?? undefined,
    xLabelOffset: new Vector2(0, -2.75),
    yLabelOffset: new Vector2(-2.25, 0)
  }}
  {axis}
  {scaleX}
  {scaleY}
>
  <TemplateComponent objects={appletObjects} />
</Canvas2D>
