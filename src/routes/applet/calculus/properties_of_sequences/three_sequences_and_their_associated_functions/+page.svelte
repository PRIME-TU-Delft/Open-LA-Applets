<script lang="ts">
  // For ease of creating the template applets
  import { AppletObject, FunctionFragment, Point } from '$lib/template/TemplateAppletObjects';
  import TemplateComponent from '$lib/template/TemplateComponent.svelte';
  import Canvas2D from '$lib/d3/Canvas2D.svelte';
  import { PrimeColor } from '$lib/utils/PrimeColors';
  import { Vector2 } from 'three';
  import { ViewBox } from '$lib/d3/ViewBox';
  import { toLatexText } from '$lib/utils/FormatString';
  import type { AxisProps } from '$lib/d3/Axis.svelte';
  import { Controls } from '$lib/controls/Controls';
  import { LegendItem } from '$lib/utils/Legend';

  let xAxisLabel: string | undefined;
  let yAxisLabel: string | undefined;
  let axis: AxisProps | undefined;

  const controls = Controls.addSlider(10, 1, 30, 1, PrimeColor.pink, {
    label: toLatexText('$N=$'),
    valueFn: (v: number) => toLatexText('$' + v.toFixed(0) + '$')
  });
  const N = $derived(controls[0]);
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

  let scaleX = 1;
  let scaleY = 1;

  xAxisLabel = 'n';
  yAxisLabel = 'y';

  // ##############
  // APPLET OBJECTS
  // ##############

  function A(n: number): number {
    return n / 2;
  }
  function B(n: number): number {
    return 5 / n ** 2;
  }
  function C(n: number): number {
    return 5 / 2 + Math.cos(n * Math.PI);
  }

  const appletObjects: AppletObject[] = $derived.by(() => {
    const appletObjects: AppletObject[] = [];
    appletObjects.push(
      new FunctionFragment(A, PrimeColor.blue, {
        domain: { xMin: 1, xMax: N },
        width: 0.06 * Math.max(1, N / 10)
      })
    );
    appletObjects.push(
      new FunctionFragment(B, PrimeColor.orange, {
        domain: { xMin: 1, xMax: N },
        width: 0.06 * Math.max(1, N / 10)
      })
    );
    appletObjects.push(
      new FunctionFragment(C, PrimeColor.green, {
        domain: { xMin: 1, xMax: N },
        width: 0.06 * Math.max(1, N / 10)
      })
    );
    for (let n = 1; n <= N; n++) {
      appletObjects.push(
        new Point(new Vector2(n, A(n)), PrimeColor.blue, {
          shape: 'square',
          radius: Math.max((0.12 * N) / 10, 0.12)
        })
      );
      appletObjects.push(
        new Point(new Vector2(n, B(n)), PrimeColor.orange, {
          shape: 'circle',
          radius: Math.max((0.12 * N) / 10, 0.12)
        })
      );
      appletObjects.push(
        new Point(new Vector2(n, C(n)), PrimeColor.green, {
          shape: 'triangle',
          radius: Math.max((0.12 * N) / 10, 0.12)
        })
      );
    }
    return appletObjects;
  });

  const initialViewBox = $derived(
    new ViewBox(
      new Vector2((-4 * N) / 10, -4), // bottom-left
      new Vector2(N + 0.5, A(N) + 2), // top-right
      0 // margin
    )
  );

  const LegendA = $derived.by(() => {
    return new LegendItem(
      '\\left(a_n\\right)_{n=1}^{\\$1}',
      PrimeColor.blue,
      'square'
    ).addAutoParam(N.toFixed(0), PrimeColor.pink);
  });
  const LegendB = $derived.by(() => {
    return new LegendItem(
      '\\left(b_n\\right)_{n=1}^{\\$1}',
      PrimeColor.orange,
      'circle'
    ).addAutoParam(N.toFixed(0), PrimeColor.pink);
  });
  const LegendC = $derived.by(() => {
    return new LegendItem(
      '\\left(c_n\\right)_{n=1}^{\\$1}',
      PrimeColor.green,
      'triangle'
    ).addAutoParam(N.toFixed(0), PrimeColor.pink);
  });
  const LegendF = $derived.by(() => {
    return new LegendItem('f(n), n\\in[1,\\$1]', PrimeColor.blue, 'square', 'dashed').addAutoParam(
      N.toFixed(0),
      PrimeColor.pink
    );
  });
  const LegendG = $derived.by(() => {
    return new LegendItem(
      'g(n), n\\in[1,\\$1]',
      PrimeColor.orange,
      'circle',
      'dashed'
    ).addAutoParam(N.toFixed(0), PrimeColor.pink);
  });
  const LegendH = $derived.by(() => {
    return new LegendItem(
      'h(n), n\\in[1,\\$1]',
      PrimeColor.green,
      'triangle',
      'dashed'
    ).addAutoParam(N.toFixed(0), PrimeColor.pink);
  });
</script>

<Canvas2D
  {controls}
  {initialViewBox}
  legendItems={[LegendA, LegendB, LegendC, LegendF, LegendG, LegendH]}
  labels={{ xLabel: xAxisLabel ?? undefined, yLabel: yAxisLabel ?? undefined }}
  {axis}
  {scaleX}
  {scaleY}
  legendFormulaPosition="top-left"
>
  <TemplateComponent objects={appletObjects} />
</Canvas2D>
