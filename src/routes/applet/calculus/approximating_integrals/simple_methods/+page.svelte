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
  import { round } from '$lib/utils/MathLib';
  import { PrimeColor } from '$lib/utils/PrimeColors';
  import { _ } from 'svelte-i18n';
  import { Vector2 } from 'three';
  import { ViewBox } from '$lib/d3/ViewBox';

  let initialViewBox: ViewBox | undefined;

  initialViewBox = new ViewBox(
    new Vector2(-3, -2), // bottom-left
    new Vector2(11, 6), // top-right
    0.5 // margin
  );

  let func = (x: number) => {
    return 4 / Math.sqrt(x + 1);
  };
  let intFunc = (x: number) => {
    return 8 * Math.sqrt(x + 1);
  };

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

  const searchParams = page?.url?.searchParams;
  const ruleParam = searchParams.get('rule');

  let defaultRule = 'applets.calculus.integration.simple_methods.left';

  if (ruleParam === 'right') {
    defaultRule = 'applets.calculus.integration.simple_methods.right';
  } else if (ruleParam === 'trapezoidal') {
    defaultRule = 'applets.calculus.integration.simple_methods.trapezoidal';
  }

  const controls = Controls.addDropdown(defaultRule, [
    'applets.calculus.integration.simple_methods.left',
    'applets.calculus.integration.simple_methods.right',
    'applets.calculus.integration.simple_methods.trapezoidal'
  ]);

  const currentRule = $derived(
    controls[0].replace('applets.calculus.integration.simple_methods.', '')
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
    let f = new Formulas(
      new Formula('\\int_{\\$1}^{\\$2} f(x) \\,dx &= \\$3')
        .addAutoParam(round(xL), PrimeColor.orange)
        .addAutoParam(round(xR), PrimeColor.orange)
        .addAutoParam(round(intFunc(xR) - intFunc(xL), 7), PrimeColor.blue),
      new Formula('\\text{\\$1} &= \\$2')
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
    }
  ];
</script>

<Canvas2D
  {draggables}
  {formulas}
  {controls}
  {initialViewBox}
  labels={{ xLabel: 'x', yLabel: 'f(x)' }}
  showFormulasDefault={false}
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
      position={new Vector2(xL - 0.1, func(xL) + 0.6)}
      latex="f(a)"
      color={PrimeColor.orange}
    />
  {:else if currentRule == 'right'}
    <Point2D color={PrimeColor.orange} position={new Vector2(xR, func(xR))} />
    <Latex2D
      position={new Vector2(xR - 0.1, func(xR) + 0.6)}
      latex="f(b)"
      color={PrimeColor.orange}
    />
  {/if}

  {#if currentRule == 'trapezoidal'}
    <Point2D color={PrimeColor.orange} position={new Vector2(xR, func(xR))} />
    <Latex2D
      position={new Vector2(xR - 0.1, func(xR) + 0.6)}
      latex="f(b)"
      color={PrimeColor.orange}
    />
  {/if}
</Canvas2D>
