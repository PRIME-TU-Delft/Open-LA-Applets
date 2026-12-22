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
  import { parseNumericalOrLatex } from '$lib/utils/Params';
  import { toLatexText } from '$lib/utils/FormatString';

  import { ViewBox } from '$lib/d3/ViewBox';

  let initialViewBox: ViewBox | undefined;

  const searchParams = page?.url?.searchParams;

  let defaultFunction = searchParams.get('function') || '\\sqrt{1 + {\\cos{(x)}}^2 }';

  const xAxisLetter = searchParams.get('xAxisLetter') || 'x';
  const functionLetter = searchParams.get('functionLetter') || 'f';

  if (xAxisLetter !== 'x') {
    defaultFunction = defaultFunction.replaceAll('x', xAxisLetter);
  }

  let defaultXL = parseNumericalOrLatex(searchParams.get('xL'), 1.5);
  let defaultXR = parseNumericalOrLatex(searchParams.get('xR'), 4.5);

  initialViewBox = new ViewBox(
    new Vector2(-4, -3), // bottom-left
    new Vector2(8, 6), // top-right
    0.5 // margin
  );
  let defaultN = parseInt(searchParams.get('n') || '5');

  const methods = [
    'applets.calculus.approximating_integrals.composite_rules.left',
    'applets.calculus.approximating_integrals.composite_rules.right',
    'applets.calculus.approximating_integrals.composite_rules.trapezium'
  ];

  let defaultRule = methods[0];
  const ruleParam = searchParams.get('rule');

  if (ruleParam == 'left') defaultRule = methods[0];
  else if (ruleParam == 'right') defaultRule = methods[1];
  else if (ruleParam == 'trapezium') defaultRule = methods[2];

  let currentFuctionString = '';

  const controls = Controls.addFunction(
    defaultFunction,
    `${functionLetter}(${xAxisLetter})`,
    PrimeColor.blue,
    xAxisLetter,
    (latex: string) => {
      currentFuctionString = latex;
    }
  )
    .addDropdown(defaultRule, methods, PrimeColor.yellow)
    .addSlider(defaultN, 1, 10, 1, PrimeColor.raspberry, {
      label: 'n=',
      valueFn: (v) => toLatexText('$' + roundString(v, 0) + '$')
    });

  const currentMethod = $derived(
    controls[1]
      .replace('applets.calculus.approximating_integrals.', '')
      .replace('composite_rules.', '')
      .toLowerCase()
  );

  let xlSnapFunc = (p: Vector2) => {
    let x = Math.min(p.x, xR);
    return new Vector2(x, 0);
  };
  let xrSnapFunc = (p: Vector2) => {
    let x = Math.max(p.x, xL);
    return new Vector2(x, 0);
  };

  const draggables = [
    new Draggable(
      new Vector2(defaultXR.value, 0),
      PrimeColor.orange,
      'b',
      xrSnapFunc,
      undefined,
      'bottom'
    ),
    new Draggable(
      new Vector2(defaultXL.value, 0),
      PrimeColor.orange,
      'a',
      xlSnapFunc,
      undefined,
      'bottom'
    )
  ];

  const xR = $derived(draggables[0].position.x);
  const xL = $derived(draggables[1].position.x);

  const func = $derived(controls[0]);

  const numRectangles = $derived(round(controls[2], 0));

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
    },
    {
      paramKey: 'function',
      defaultValue: '\\sqrt{1 + {\\cos{(x)}}^2 }',
      description: 'Default function value, in latex form',
      currentValue: () => currentFuctionString
    },
    {
      paramKey: 'n',
      defaultValue: 5,
      description: 'Default number of rectangles',
      currentValue: () => numRectangles.toString()
    },
    {
      paramKey: 'xL',
      defaultValue: 1.5,
      description: 'Default value for left bound (xL)',
      currentValue: () => xL.toFixed(2).toString()
    },
    {
      paramKey: 'xR',
      defaultValue: 4.5,
      description: 'Default value for right bound (xR)',
      currentValue: () => xR.toFixed(2).toString()
    },
    {
      paramKey: 'xAxisLetter',
      defaultValue: 'x',
      description: 'Letter used for the horizontal axis',
      currentValue: () => xAxisLetter
    },
    {
      paramKey: 'functionLetter',
      defaultValue: 'f',
      description: 'Letter used for the function',
      currentValue: () => functionLetter
    }
  ];
</script>

<Canvas2D
  axis={{ showAxisNumbersX: true, showAxisNumbersY: true }}
  {controls}
  {draggables}
  {initialViewBox}
  labels={{ xLabel: xAxisLetter, yLabel: `${functionLetter}(${xAxisLetter})` }}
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
