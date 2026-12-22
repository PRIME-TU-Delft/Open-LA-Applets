<script lang="ts">
  import { Controls } from '$lib/controls/Controls';
  import Canvas2D from '$lib/d3/Canvas2D.svelte';
  import Point2D from '$lib/d3/Point2D.svelte';
  import { round, roundString } from '$lib/utils/MathLib';
  import { PrimeColor } from '$lib/utils/PrimeColors';
  import { Vector2 } from 'three';
  import { Draggable } from '$lib/controls/Draggables.svelte';
  import ExplicitFunction2D from '$lib/d3/ExplicitFunction2D.svelte';
  import Polygon2D from '$lib/d3/Polygon2D.svelte';
  import { page } from '$app/state';
  import { appletState } from '$lib/stores/applet.svelte';
  import { toLatexText } from '$lib/utils/FormatString';
  import { ViewBox } from '$lib/d3/ViewBox';

  let initialViewBox: ViewBox | undefined;

  initialViewBox = new ViewBox(
    new Vector2(-3, -3), // bottom-left
    new Vector2(11, 6), // top-right
    0.5 // margin
  );

  const searchParams = page?.url?.searchParams;
  const ruleParam = searchParams.get('rule');

  const methods = [
    'applets.calculus.approximating_integrals.composite_rules.left',
    'applets.calculus.approximating_integrals.composite_rules.right',
    'applets.calculus.approximating_integrals.composite_rules.trapezium'
  ];

  let defaultRule = methods[0];

  if (ruleParam == 'left') defaultRule = methods[0];
  else if (ruleParam == 'right') defaultRule = methods[1];
  else if (ruleParam == 'trapezium') defaultRule = methods[2];

  const controls = Controls.addDropdown(defaultRule, methods, PrimeColor.yellow).addSlider(
    5,
    1,
    10,
    1,
    PrimeColor.raspberry,
    { label: toLatexText('$n=$'), valueFn: (v) => toLatexText('$' + roundString(v, 0) + '$') }
  );

  const currentMethod = $derived(
    controls[0]
      .replace('applets.calculus.approximating_integrals.', '')
      .replace('composite_rules.', '')
      .toLowerCase()
  );

  let xlSnapFunc = (p: Vector2) => {
    let x = Math.max(Math.min(p.x, xR), -0.99);
    return new Vector2(x, 0);
  };
  let xrSnapFunc = (p: Vector2) => {
    let x = Math.max(p.x, xL);
    return new Vector2(x, 0);
  };

  const draggables = [
    new Draggable(new Vector2(4.5, 0), PrimeColor.orange, 'b', xrSnapFunc, undefined, 'bottom'),
    new Draggable(new Vector2(1.5, 0), PrimeColor.orange, 'a', xlSnapFunc, undefined, 'bottom')
  ];

  const xR = $derived(draggables[0].position.x);
  const xL = $derived(draggables[1].position.x);

  let func = (x: number) => {
    return 4 / Math.sqrt(x + 1);
  };

  const numRectangles = $derived(round(controls[1], 0));

  const rects = $derived.by(() => {
    const dx = (xR - xL) / numRectangles;
    const newRects = [];
    for (let i = 0; i < numRectangles; i++) {
      const x1 = xL + i * dx;
      const x2 = x1 + dx;

      if (currentMethod === 'trapezium') {
        const y1 = func(x1);
        const y2 = func(x2);
        newRects.push({
          points: [new Vector2(x1, 0), new Vector2(x1, y1), new Vector2(x2, y2), new Vector2(x2, 0)]
        });
      } else {
        const y = func(currentMethod === 'right' ? x2 : x1);
        newRects.push({
          points: [new Vector2(x1, 0), new Vector2(x1, y), new Vector2(x2, y), new Vector2(x2, 0)]
        });
      }
    }
    return newRects;
  });

  // The trapezium rule samples every partition point; the other rules sample one point per interval
  const samples = $derived.by(() => {
    const dx = (xR - xL) / numRectangles;
    const indices = Array.from({ length: numRectangles }, (_, i) =>
      currentMethod === 'right' ? i + 1 : i
    );
    if (currentMethod === 'trapezium') indices.push(numRectangles);
    return indices.map((i) => {
      const x = xL + i * dx;
      return new Vector2(x, func(x));
    });
  });

  appletState.URLParamsInfo = [
    {
      paramKey: 'rule',
      defaultValue: 'left',
      description: 'Default integration rule (left, right, trapezium)',
      currentValue: () => currentMethod
    }
  ];
</script>

<Canvas2D
  axis={{ showAxisNumbersX: true, showAxisNumbersY: true }}
  {controls}
  {draggables}
  {initialViewBox}
  labels={{ xLabel: 'x', yLabel: 'f(x)' }}
>
  <ExplicitFunction2D
    {func}
    color={PrimeColor.blue}
    stepSize={0.1}
    integral={{ xLeft: xL, xRight: xR, fillStyle: 'full' }}
  />

  {#each rects as rect, index (index)}
    <Polygon2D points={rect.points} color={PrimeColor.orange} fillStyle="dashed" />
  {/each}

  {#each samples as sample, index (index)}
    <Point2D
      position={sample}
      color={PrimeColor.orange}
      radius={0.06}
      text={`${round(sample.y, 2)}`}
      showTextOnlyOnHover={true}
      fontSize={0.5}
      offset={sample.y > 0 ? new Vector2(0, 0.3) : new Vector2(0, -0.1)}
    />
  {/each}
</Canvas2D>
