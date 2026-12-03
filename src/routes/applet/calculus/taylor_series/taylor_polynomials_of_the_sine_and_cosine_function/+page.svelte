<script lang="ts">
  // For ease of creating the template applets
  import Canvas2D from '$lib/d3/Canvas2D.svelte';
  import { PrimeColor } from '$lib/utils/PrimeColors';
  import { Vector2 } from 'three';
  import { untrack } from 'svelte';
  import { ViewBox } from '$lib/d3/ViewBox';
  import type { AxisProps } from '$lib/d3/Axis.svelte';
  import { Draggable } from '$lib/controls/Draggables.svelte';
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
    new Vector2(-10.5, -2), // bottom-left
    new Vector2(10.5, 4), // top-right
    0.25 // margin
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
  function factorial(n: number): number {
    if (n == 0) {
      return 1;
    } else {
      return n * factorial(n - 1);
    }
  }
  const controls = Controls.addSlider(5, 0, 20, 1, PrimeColor.pink, {
    label: toLatexText('$n=$'),
    valueFn: (v: number) => toLatexText(v.toFixed(0)),
    animationStep: 1,
    playSpeed: 1000
  }).addToggle(false, toLatexText('$f(x)=\\sin(x)$'), PrimeColor.blue, {
    isSwitch: true,
    switchRightSide: toLatexText('$f(x)=\\cos(x)$'),
    switchRightSideColor: PrimeColor.purple
  });

  const func = $derived((x: number) => (controls[1] ? Math.cos(x) : Math.sin(x)));
  function funcT(x: number, n: number, x0: number): number {
    let value = 0;
    for (let k = 0; k <= n; k++) {
      value += (Math.pow(x - x0, k) * func((Math.PI / 2) * k + x0)) / factorial(k);
    }
    return value;
  }

  const initX = 0;
  const initY = func(initX);
  function SnapToGrid(position: Vector2): Vector2 {
    const snappedX = Number(position.x.toFixed(1));
    const snappedY = func(snappedX);

    return new Vector2(snappedX, snappedY);
  }
  const draggables = [
    new Draggable(
      new Vector2(initX, initY),
      PrimeColor.darkGreen,
      undefined,
      SnapToGrid,
      undefined,
      undefined,
      0.16
    )
  ];

  // Re-snap the draggable whenever the toggle changes, so it stays on the newly selected function
  $effect(() => {
    void controls[1];
    untrack(() => {
      const p = draggables[0].position;
      draggables[0].position = new Vector2(p.x, p.y);
    });
  });

  const Legends = $derived.by(() => {
    const x = draggables[0].position.x;
    const n = controls[0];
    const LegendF = new LegendItem(
      'f(x)=\\' + (controls[1] ? 'cos' : 'sin') + '(x)',
      controls[1] ? PrimeColor.purple : PrimeColor.blue,
      'circle'
    );
    const legendT = new LegendItem('T_{\\$2}(x) \\text{ around } \\$1', PrimeColor.orange, 'square')
      .addAutoParam(x.toFixed(3).replace(/\.?0+$/, ''), PrimeColor.darkGreen)
      .addAutoParam(n.toFixed(0), PrimeColor.pink);
    return [LegendF, legendT];
  });
</script>

<Canvas2D
  {controls}
  {draggables}
  {initialViewBox}
  legendItems={Legends}
  labels={{ xLabel: xAxisLabel ?? undefined, yLabel: yAxisLabel ?? undefined }}
  {axis}
  {scaleX}
  {scaleY}
  legendFormulaPosition="top-left"
>
  {@const x0 = draggables[0].position.x}
  {@const n = controls[0]}
  <ExplicitFunction2D
    func={(x: number) => func(x)}
    color={controls[1] ? PrimeColor.purple : PrimeColor.blue}
    width={0.16}
  />
  <ExplicitFunction2D func={(x: number) => funcT(x, n, x0)} color={PrimeColor.orange} width={0.1} />
</Canvas2D>
