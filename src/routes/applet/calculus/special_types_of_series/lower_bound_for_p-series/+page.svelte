<script lang="ts">
  // For ease of creating the template applets
  import {
    AppletObject,
    Polygon,
    Text,
    FunctionFragment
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
  let axis: AxisProps | undefined;

  // ##############
  // APPLET OBJECTS
  // ##############
  const controls = Controls.addSlider(0.5, 0.1, 0.9, 0.05, PrimeColor.purple, {
    label: toLatexText('$p=$'),
    valueFn: (v: number) => toLatexText(v.toFixed(2).replace(/\.?0+$/, '')),
    animationStep: 1,
    loop: true,
    playSpeed: 500
  }).addSlider(4, 0, 29, 1, PrimeColor.orange, {
    label: toLatexText('$N=$'),
    valueFn: (v: number) => toLatexText(v.toFixed(0)),
    animationStep: 1,
    loop: true,
    playSpeed: 500
  });
  const p = $derived(controls[0]);
  const N = $derived(controls[1]);

  // Make the squares and rectangles
  const { Rectangles, TopCenters } = $derived.by(() => {
    const Rectangles: Vector2[][] = [];
    const TopCenters: Vector2[] = [];
    for (let n = 1; n <= N; n++) {
      const newPoly: Vector2[] = [
        new Vector2(n, 0),
        new Vector2(n + 1, 0),
        new Vector2(n + 1, 1 / Math.pow(n, p)),
        new Vector2(n, 1 / Math.pow(n, p))
      ];
      Rectangles.push(newPoly);
      TopCenters.push(new Vector2(n + 0.5, 1 / Math.pow(n, p)));
    }

    return { Rectangles, TopCenters };
  });

  const appletObjects: AppletObject[] = $derived.by(() => {
    const appletObjects: AppletObject[] = [];
    Rectangles.forEach((poly, ip) => {
      if (ip == 0) {
        appletObjects.push(
          new Polygon(poly, PrimeColor.blue, {
            fillStyle: 'full',
            fillColor: PrimeColor.blue + PrimeColor.opacity(0.15),
            width: 1,
            legendText: 's_{N}=\\sum_{n=1}^{N}\\frac{1}{n^p}'
          })
        );
      } else {
        appletObjects.push(
          new Polygon(poly, PrimeColor.blue, {
            fillStyle: 'full',
            fillColor: PrimeColor.blue + PrimeColor.opacity(0.15),
            width: 1
          })
        );
      }
    });
    TopCenters.forEach((point, pi) => {
      const denom = Math.pow(pi + 1, p);
      appletObjects.push(
        new Text(
          denom == 1 ? '1' : '\\frac{1}{' + denom.toFixed(2).replace(/\.?0+$/, '') + '}',
          point.clone().add(new Vector2(0, 0.25 / 4)),
          PrimeColor.black,
          { alignX: 'center', alignY: 'bottom' },
          0.85
        )
      );
    });
    appletObjects.push(
      new FunctionFragment((x) => 1 / Math.pow(x, p), PrimeColor.darkGreen, {
        width: 0.04,
        legendText: 'f(x)=\\frac{1}{x^p}',
        domain: { xMin: 0 },
        stepSize: 0.001
      })
    );
    return appletObjects;
  });
  initialViewBox = new ViewBox(
    new Vector2(-1.5, -1), // bottom-left
    new Vector2(14.5, 2), // top-right
    0 // margin
  );

  axis = {
    showOrigin: true,
    showAxisNumbersX: true,
    showAxisNumbersY: true,
    logarithmicX: false,
    logarithmicY: false,
    skipX: 0,
    skipY: 1,
    showAxisX: true,
    showAxisY: true,
    showGridLinesX: true,
    showGridLinesY: true
  };
</script>

<Canvas2D
  {controls}
  {initialViewBox}
  {axis}
  legendItems={getLegend(appletObjects)}
  labels={{ xLabel: 'x', yLabel: 'y' }}
  scaleY={4}
>
  <TemplateComponent objects={appletObjects} />
</Canvas2D>
