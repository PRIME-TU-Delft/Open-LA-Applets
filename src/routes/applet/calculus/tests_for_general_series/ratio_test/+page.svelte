<script lang="ts">
  // For ease of creating the template applets
  import { AppletObject, LineFragment, Point } from '$lib/template/TemplateAppletObjects';
  import TemplateComponent from '$lib/template/TemplateComponent.svelte';
  import Canvas2D from '$lib/d3/Canvas2D.svelte';
  import { PrimeColor } from '$lib/utils/PrimeColors';
  import { Vector2 } from 'three';
  import { ViewBox } from '$lib/d3/ViewBox';
  import { getLegend } from '$lib/template/ObjectFormulas';
  import { toLatexText } from '$lib/utils/FormatString';
  import type { AxisProps } from '$lib/d3/Axis.svelte';

  let initialViewBox: ViewBox | undefined;
  let xAxisLabel: string | undefined;
  let yAxisLabel: string | undefined;
  let axis: AxisProps | undefined;

  initialViewBox = new ViewBox(
    new Vector2(-8, -0.25), // bottom-left
    new Vector2(60, 2), // top-right
    0.25 // margin
  );

  axis = {
    showOrigin: false,
    showAxisNumbersX: true,
    showAxisNumbersY: true,
    logarithmicX: false,
    logarithmicY: false,
    skipX: 0,
    skipY: 0
  };

  let scaleX = 1 / 4;
  let scaleY = 4;

  xAxisLabel = 'n';
  yAxisLabel = 'y';

  const startN = 1;
  const endN = 30 / scaleX;

  function Map(x: number): number {
    return 0.75 + Math.pow(-1, x + 1) / Math.pow(x, 0.55);
  }

  const baseSize = 0.12;

  const appletObjects: AppletObject[] = [
    new Point(new Vector2(startN, Map(startN)), PrimeColor.blue, {
      legendText: toLatexText(
        '$\\left(r_n\\right)_{n=1}^{\\infty}$ with $r_n=\\left|\\dfrac{a_{n+1}}{a_{n}}\\right|$'
      ),
      radius: 1.5 * baseSize
    })
  ];
  for (let n = 2; n <= endN; n++) {
    appletObjects.push(
      new Point(new Vector2(n, Map(n)), PrimeColor.blue, {
        radius: 1.5 * baseSize
      })
    );
    appletObjects.push(
      new LineFragment(new Vector2(n, Map(n)), new Vector2(n - 1, Map(n - 1)), PrimeColor.black, {
        isDashed: true
      })
    );
  }
</script>

<Canvas2D
  {initialViewBox}
  legendItems={getLegend(appletObjects)}
  labels={{ xLabel: xAxisLabel ?? undefined, yLabel: yAxisLabel ?? undefined }}
  {axis}
  {scaleX}
  {scaleY}
>
  <TemplateComponent objects={appletObjects} />
</Canvas2D>
