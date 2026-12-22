<script lang="ts">
  import { page } from '$app/state';
  import { Controls } from '$lib/controls/Controls';
  import { Draggable } from '$lib/controls/Draggables.svelte';
  import Canvas2D from '$lib/d3/Canvas2D.svelte';
  import ExplicitFunction2D from '$lib/d3/ExplicitFunction2D.svelte';
  import Latex2D from '$lib/d3/Latex2D.svelte';
  import Line2D from '$lib/d3/Line2D.svelte';
  import Parallelogram2D from '$lib/d3/Parallelogram2D.svelte';
  import Point2D from '$lib/d3/Point2D.svelte';
  import Polygon2D from '$lib/d3/Polygon2D.svelte';
  import { appletState } from '$lib/stores/applet.svelte';
  import { Formula, Formulas } from '$lib/utils/Formulas';
  import { referenceIntegral, round } from '$lib/utils/MathLib';
  import { parseNumericalOrLatex } from '$lib/utils/Params';
  import { PrimeColor } from '$lib/utils/PrimeColors';
  import { _ } from 'svelte-i18n';
  import { Vector2 } from 'three';
  import { ViewBox } from '$lib/d3/ViewBox';

  let initialViewBox: ViewBox | undefined;

  initialViewBox = new ViewBox(
    new Vector2(-6, -2), // bottom-left
    new Vector2(6, 3), // top-right
    0.5 // margin
  );

  let xlSnapFunc = (p: Vector2) => {
    let x = Math.min(p.x, xR);
    return new Vector2(x, 0);
  };
  let xrSnapFunc = (p: Vector2) => {
    let x = Math.max(p.x, xL);
    return new Vector2(x, 0);
  };

  const searchParams = page?.url?.searchParams;
  const ruleParam = searchParams.get('rule');

  let defaultRule = 'applets.calculus.integration.simple_methods.left';

  if (ruleParam === 'right') {
    defaultRule = 'applets.calculus.integration.simple_methods.right';
  } else if (ruleParam === 'trapezoidal') {
    defaultRule = 'applets.calculus.integration.simple_methods.trapezoidal';
  }

  let defaultFunction = searchParams.get('function') || '\\sqrt{1 + {\\cos{(x)}}^2 }';

  const xAxisLetter = searchParams.get('xAxisLetter') || 'x';
  const functionLetter = searchParams.get('functionLetter') || 'f';

  if (xAxisLetter !== 'x') {
    defaultFunction = defaultFunction.replaceAll('x', xAxisLetter);
  }

  let currentFunctionString = '';

  const controls = Controls.addFunction(
    defaultFunction,
    `${functionLetter}(${xAxisLetter})`,
    PrimeColor.blue,
    xAxisLetter,
    (latex: string) => {
      currentFunctionString = latex;
    }
  ).addDropdown(defaultRule, [
    'applets.calculus.integration.simple_methods.left',
    'applets.calculus.integration.simple_methods.right',
    'applets.calculus.integration.simple_methods.trapezoidal'
  ]);

  const urlXL = searchParams.get('xL');
  const urlXR = searchParams.get('xR');

  let xLResult = parseNumericalOrLatex(urlXL, 1.5);
  let xRResult = parseNumericalOrLatex(urlXR, 4.5);

  let defaultXL: number = xLResult.value;
  let defaultXR: number = xRResult.value;

  let isXLLatex = xLResult.isLatex;
  let isXRLatex = xRResult.isLatex;

  const draggables = [
    new Draggable(
      new Vector2(defaultXR, 0),
      PrimeColor.orange,
      `{${xAxisLetter}}_R`,
      xrSnapFunc,
      undefined,
      'bottom'
    ),
    new Draggable(
      new Vector2(defaultXL, 0),
      PrimeColor.orange,
      `${xAxisLetter}_L`,
      xlSnapFunc,
      undefined,
      'bottom'
    )
  ];

  let func = $derived(controls[0]);

  let funcPoints = (x: number) => {
    let result = func(x);

    if (Number.isNaN(result)) return 0;

    return result;
  };

  const currentRule = $derived(
    controls[1].replace('applets.calculus.integration.simple_methods.', '')
  );

  const xR = $derived(draggables[0].position.x);
  const xL = $derived(draggables[1].position.x);

  const area = $derived.by(() => {
    if (currentRule == 'left') return func(xL) * (xR - xL);
    if (currentRule == 'right') return func(xR) * (xR - xL);
    if (currentRule == 'trapezoidal') return ((func(xL) + func(xR)) * (xR - xL)) / 2;

    return 0;
  });

  const formulas = $derived.by(() => {
    const ref = referenceIntegral(func, xL, xR);
    const integralDisplay = ref.confident ? round(ref.value, 7) : '?';

    let f = new Formulas(
      new Formula(`\\int_{\\$1}^{\\$2} \\$4 \\,d${xAxisLetter} = \\$3`)
        .addAutoParam(isXLLatex && xL == defaultXL ? urlXL || '' : round(xL), PrimeColor.orange)
        .addAutoParam(isXRLatex && xR == defaultXR ? urlXR || '' : round(xR), PrimeColor.orange)
        .addAutoParam(integralDisplay, PrimeColor.blue)
        .addAutoParam(`${functionLetter}(${xAxisLetter})`, PrimeColor.blue),
      new Formula('\\text{\\$1} = \\$2')
        .addAutoParam($_('applets.common.area'))
        .addAutoParam(round(area, 7), PrimeColor.orange)
    ).align();

    return f;
  });

  appletState.URLParamsInfo = [
    {
      paramKey: 'rule',
      defaultValue: 'left',
      description: 'Default integration rule (left, right, trapezoidal)',
      currentValue: () => currentRule
    },
    {
      paramKey: 'function',
      defaultValue: '\\sqrt{1 + {\\cos{(x)}}^2 }',
      description: 'Default function value, in latex form',
      currentValue: () => currentFunctionString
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
  {draggables}
  {formulas}
  {controls}
  {initialViewBox}
  labels={{ xLabel: xAxisLetter, yLabel: `${functionLetter}(${xAxisLetter})` }}
  showFormulasDefault
>
  <ExplicitFunction2D
    {func}
    color={PrimeColor.blue}
    integral={{
      xLeft: xL,
      xRight: xR,
      fillStyle: 'full'
    }}
  />

  {#if currentRule == 'left'}
    <Parallelogram2D
      points={[new Vector2(xL, 0), new Vector2(xR, 0), new Vector2(xL, func(xL))]}
      color={PrimeColor.orange + PrimeColor.opacity(0.6)}
      strokeColor={PrimeColor.orange}
      strokeWidth={1}
      fillStyle="dashed"
    />
  {:else if currentRule == 'right'}
    <Parallelogram2D
      points={[new Vector2(xL, 0), new Vector2(xR, 0), new Vector2(xL, func(xR))]}
      color={PrimeColor.orange + PrimeColor.opacity(0.6)}
      strokeColor={PrimeColor.orange}
      strokeWidth={1}
      fillStyle="dashed"
    />
  {:else if currentRule == 'trapezoidal'}
    <Polygon2D
      points={[
        new Vector2(xL, 0),
        new Vector2(xR, 0),
        new Vector2(xR, func(xR)),
        new Vector2(xL, func(xL))
      ]}
      color={PrimeColor.orange + PrimeColor.opacity(0.6)}
      strokeColor={PrimeColor.orange}
      strokeWidth={1}
      fillStyle="dashed"
    />
  {/if}

  {#if currentRule != 'right'}
    <Point2D color={PrimeColor.orange} position={new Vector2(xL, func(xL))} />
    <Latex2D
      position={new Vector2(xL - 0.1, funcPoints(xL) + 0.6)}
      latex={`${functionLetter}({${xAxisLetter}}_L)`}
      color={PrimeColor.orange}
    />
  {:else if currentRule == 'right'}
    <Point2D color={PrimeColor.orange} position={new Vector2(xR, func(xR))} />
    <Latex2D
      position={new Vector2(xR - 0.1, funcPoints(xR) + 0.6)}
      latex={`${functionLetter}({${xAxisLetter}}_R)`}
      color={PrimeColor.orange}
    />
  {/if}

  {#if currentRule == 'trapezoidal'}
    <Point2D color={PrimeColor.orange} position={new Vector2(xR, func(xR))} />
    <Latex2D
      position={new Vector2(xR - 0.1, funcPoints(xR) + 0.6)}
      latex={`${functionLetter}({${xAxisLetter}}_R)`}
      color={PrimeColor.orange}
    />
  {/if}
</Canvas2D>
