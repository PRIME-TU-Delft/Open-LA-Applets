<script lang="ts">
  import { Controls } from '$lib/controls/Controls';
  import Canvas2D from '$lib/d3/Canvas2D.svelte';
  import Point2D from '$lib/d3/Point2D.svelte';
  import { toLatexText } from '$lib/utils/FormatString';
  import { Formula, Formulas } from '$lib/utils/Formulas';
  import { LegendItem, Shape } from '$lib/utils/Legend';
  import { round } from '$lib/utils/MathLib';
  import { PrimeColor } from '$lib/utils/PrimeColors';
  import { _ } from 'svelte-i18n';
  import { Vector2 } from 'three';
  import { ViewBox } from '$lib/d3/ViewBox';

  let initialViewBox: ViewBox | undefined;

  initialViewBox = new ViewBox(
    new Vector2(-3, -7), // bottom-left
    new Vector2(3, 1), // top-right
    0.5 // margin
  );

  let func = (t: number) => {
    return Math.sqrt(1 + Math.pow(Math.cos(t), 2));
  };
  let I = 1.058095501; // TODO: actually calculate it?

  let L = 0;
  let R = Math.PI / 4;

  let area = (xL: number, xR: number) => {
    return {
      left: func(xL) * (xR - xL),
      right: func(xR) * (xR - xL),
      trapezium: ((func(xL) + func(xR)) * (xR - xL)) / 2
    };
  };

  let areaFull = (L: number, H: number, N: number) => {
    let currentArea = {
      left: 0,
      right: 0,
      trapezium: 0
    };

    for (let i = 0; i < N; i++) {
      let x = L + i * H;
      let a = area(x, x + H);

      currentArea['left'] += a['left'];
      currentArea['right'] += a['right'];
      currentArea['trapezium'] += a['trapezium'];
    }

    return currentArea;
  };

  let animationOn = $state(false);

  const controls = Controls.addSlider(6, 1, 50, 1, PrimeColor.raspberry, {
    label: toLatexText('$h=$'),
    valueFn: (v: number) => toLatexText('$' + round(1 / (4 * Math.round(v)), 4) + '\\pi$'),
    onStartChanging: () => {
      animationOn = true;
    },
    onStopChanging: () => {
      animationOn = false;
    },
    animationStep: 1
  })
    .addToggle(
      true,
      toLatexText($_('applets.calculus.approximating_integrals.method_errors.left')),
      PrimeColor.orange
    )
    .addToggle(
      true,
      toLatexText($_('applets.calculus.approximating_integrals.method_errors.right')),
      PrimeColor.blue
    )
    .addToggle(
      true,
      toLatexText($_('applets.calculus.approximating_integrals.method_errors.trapezium')),
      PrimeColor.darkGreen
    );

  const formulas = $derived.by(() => {
    return new Formulas(
      new Formula('f(t) &= \\sqrt{1+\\cos^2(t)}'),
      new Formula('\\int_0^{\\frac{\\pi}{4}} f(t) \\; \\text{d}t &\\approx 1.058')
    ).align();
  });

  const legendItems = $derived([
    new LegendItem(
      toLatexText($_('applets.calculus.approximating_integrals.simple_methods.left')),
      PrimeColor.orange,
      Shape.Circle
    ),
    new LegendItem(
      toLatexText($_('applets.calculus.approximating_integrals.simple_methods.right')),
      PrimeColor.blue,
      Shape.Square
    ),
    new LegendItem(
      toLatexText($_('applets.calculus.approximating_integrals.simple_methods.trapezium')),

      PrimeColor.darkGreen,
      Shape.Triangle
    )
  ]);

  const N = $derived(Math.round(controls[0]));
  const h = $derived((R - L) / N);

  let areaDict = $derived(areaFull(L, h, N));

  type MethodsDict = { left: number; right: number; trapezium: number };

  let errors = (areaDict: MethodsDict) => {
    return {
      left: Math.abs(I - areaDict['left']),
      right: Math.abs(I - areaDict['right']),
      trapezium: Math.abs(I - areaDict['trapezium'])
    };
  };

  let errorsDraggable = $derived(errors(areaDict));

  type PointErrors = {
    pointX: number;
    errors: MethodsDict;
  };

  let errorsPredefined: PointErrors[] = [];

  let Npoints = [1, 2, 4, 8, 16, 32];
  Npoints.forEach((n) => {
    let h = (R - L) / n;
    let a = areaFull(L, h, n);

    errorsPredefined.push({ pointX: h, errors: errors(a) });
  });
</script>

<Canvas2D
  {controls}
  {formulas}
  {legendItems}
  scaleX={2}
  axis={{
    showOrigin: false,
    logarithmicX: true,
    logarithmicY: true
  }}
  {initialViewBox}
  title={$_('applets.calculus.approximating_integrals.method_errors.title')}
  labels={{
    xLabel: 'h',
    xLabelPosition: 'center',
    yLabel: `\\text{${$_('applets.calculus.approximating_integrals.method_errors.absolute_error')}}`,
    yLabelPosition: 'center',
    yLabelOffset: new Vector2(0.4, 0),
    yLabelRotate: true
  }}
>
  {#each errorsPredefined as pE (pE.pointX)}
    {@const x = Math.log10(pE.pointX)}
    {@const left = Math.log10(pE.errors['left'])}
    {@const right = Math.log10(pE.errors['right'])}
    {@const trapezium = Math.log10(pE.errors['trapezium'])}

    {@const opacity = !animationOn ? 1 : 0.5}

    {#if controls[1]}
      <Point2D position={new Vector2(x, left)} color={PrimeColor.orange} {opacity} shape="circle" />
    {/if}
    {#if controls[2]}
      <Point2D
        position={new Vector2(x, right)}
        color={PrimeColor.blue}
        {opacity}
        radius={0.085}
        shape="square"
      />
    {/if}
    {#if controls[3]}
      <Point2D
        position={new Vector2(x, trapezium)}
        color={PrimeColor.darkGreen}
        {opacity}
        shape="triangle"
      />
    {/if}
  {/each}

  {@const hX = Math.log10(h)}
  {@const opacity = animationOn ? 1 : 0.5}

  {#if controls[1]}
    <Point2D
      position={new Vector2(hX, Math.log10(errorsDraggable['left']))}
      color={PrimeColor.orange}
      {opacity}
      shape="circle"
    />
  {/if}
  {#if controls[2]}
    <Point2D
      position={new Vector2(hX, Math.log10(errorsDraggable['right']))}
      color={PrimeColor.blue}
      {opacity}
      shape="square"
      radius={0.085}
    />
  {/if}
  {#if controls[3]}
    <Point2D
      position={new Vector2(hX, Math.log10(errorsDraggable['trapezium']))}
      color={PrimeColor.darkGreen}
      {opacity}
      shape="triangle"
    />
  {/if}
</Canvas2D>
