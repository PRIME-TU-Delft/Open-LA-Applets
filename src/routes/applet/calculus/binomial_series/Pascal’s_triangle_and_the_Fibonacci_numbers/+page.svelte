<script lang="ts">
  // For ease of creating the template applets
  import { AppletObject, LineFragment, Text } from '$lib/template/TemplateAppletObjects';
  import TemplateComponent from '$lib/template/TemplateComponent.svelte';
  import Canvas2D from '$lib/d3/Canvas2D.svelte';
  import { PrimeColor } from '$lib/utils/PrimeColors';
  import { Vector2 } from 'three';
  import { ViewBox } from '$lib/d3/ViewBox';
  import { getLegend } from '$lib/template/ObjectFormulas';
  import { toLatexText } from '$lib/utils/FormatString';
  import type { AxisProps } from '$lib/d3/Axis.svelte';
  import { Controls } from '$lib/controls/Controls';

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

  // ####
  // AXIS
  // ####
  // here are the default settings for axis, you can change them

  // (remove if unnecessary)
  axis = {
    showOrigin: false,
    showAxisNumbersX: false,
    showAxisNumbersY: false,
    logarithmicX: false,
    logarithmicY: false,
    skipX: -1,
    skipY: -1,
    showAxisX: false,
    showAxisY: false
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
  const controls = Controls.addSlider(8, 2, 15, 1, PrimeColor.blue, {
    label: toLatexText('$N=$'),
    valueFn: (v: number) => toLatexText('$' + v.toFixed(0) + '$')
  });
  const rows = $derived(controls[0]); // so show from n=0 to n=rows-1

  // Vertical spacing is tied to horizontal spacing so neighbouring entries form equilateral triangles
  const dx = 1.5;
  const dy = (dx * Math.sqrt(3)) / 2;

  function binomial(n: number, k: number): number {
    if (Number.isNaN(n) || Number.isNaN(k)) return NaN;
    if (k < 0 || k > n) return 0;
    if (k === 0 || k === n) return 1;

    // Use symmetry property: C(n, k) === C(n, n - k) to minimize iterations
    if (k > n - k) {
      k = n - k;
    }

    let result = 1;
    for (let i = 1; i <= k; i++) {
      result = (result * (n - i + 1)) / i;
    }

    return Math.round(result); // Math.round prevents minor floating-point inaccuracies
  }

  function fibonacci(n: number): number {
    if (Number.isNaN(n)) return NaN;
    let result = 0;
    const N = Math.floor((n - 1) / 2);
    for (let k = 0; k < N + 1; k++) {
      result += binomial(n - k - 1, k);
    }
    return result;
  }

  const appletObjects: AppletObject[] = $derived.by(() => {
    const appletObjects: AppletObject[] = [];
    for (let n = 0; n < rows; n++) {
      for (let k = 0; k < n + 1; k++) {
        appletObjects.push(
          new Text(
            binomial(n, k).toFixed(0),
            new Vector2((k - n / 2) * dx, -n * dy),
            PrimeColor.black,
            {
              alignX: 'center',
              alignY: 'center'
            },
            Math.min((1.5 * 8) / rows, 1.5)
          )
        );
      }
      appletObjects.push(
        new Text(
          '(' + n.toFixed(0) + ')',
          new Vector2((-rows / 2 - 0.5) * dx, -n * dy),
          PrimeColor.black,
          {
            alignX: 'center',
            alignY: 'center'
          },
          Math.min((1.5 * 8) / rows, 1.5)
        )
      );
      // The shallow diagonal starting at the last entry of row n runs up-left; its sum is F(n+1)
      const start = new Vector2((n / 2) * dx, -n * dy);
      const step = new Vector2(-1.5 * dx, dy); // one entry further along the diagonal
      const lineOverhang = 0.65; // same overhang (in diagonal steps) at both ends of the line
      // The line ends at n/2 steps (not floor) so all upper-left endpoints lie on one line parallel to the left side
      appletObjects.push(
        new LineFragment(
          start.clone().addScaledVector(step, -lineOverhang),
          start.clone().addScaledVector(step, n / 2 + lineOverhang),
          PrimeColor.red
        )
      );
      appletObjects.push(
        new Text(
          fibonacci(n + 1).toFixed(0),
          start.clone().addScaledVector(step, -0.9),
          PrimeColor.red,
          {
            alignX: 'center',
            alignY: 'center'
          },
          Math.min((1.5 * 8) / rows, 1.5)
        )
      );
    }
    return appletObjects;
  });

  // (remove if unnecessary)
  const initialViewBox = $derived(
    new ViewBox(
      new Vector2((-rows / 2 - 0.5) * dx - rows / 8, -rows * dy - rows / 8 - 1.5), // bottom-left
      new Vector2((rows / 2 + 1.5) * dx + rows / 8, rows / 8), // top-right
      0 // margin
    )
  );
</script>

<Canvas2D
  {controls}
  {initialViewBox}
  legendItems={getLegend(appletObjects)}
  {axis}
  {scaleX}
  {scaleY}
>
  <TemplateComponent objects={appletObjects} />
</Canvas2D>
