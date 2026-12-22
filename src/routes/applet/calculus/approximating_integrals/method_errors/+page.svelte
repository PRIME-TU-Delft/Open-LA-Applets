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
    return Math.sqrt(1 + Math.pow(1-0.5*Math.pow(t,2), 2));
  };
  let I = 1.0742902529024791; // TODO: actually calculate it?

  let L = 0;
  let R = 0.8;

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

  const controls = Controls.addSlider(1, 1, 1024, 1, PrimeColor.raspberry, {
    label: toLatexText('$n=$'),
    valueFn: (v: number) => toLatexText('$' + Math.round(v) + '$'),
    onStartChanging: () => {
      animationOn = true;
    },
    onStopChanging: () => {
      animationOn = false;
    },
    animationStep: 1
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

  let Npoints = [1, 2, 4, 8, 16, 32,64,128,256,512,1024];
  Npoints.forEach((n) => {
    let h = (R - L) / n;
    let a = areaFull(L, h, n);

    errorsPredefined.push({ pointX: h, errors: errors(a) });
  });
</script>

<Canvas2D
  {controls}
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

      <Point2D position={new Vector2(x, left)} color={PrimeColor.orange} {opacity} shape="circle" />
      <Point2D
        position={new Vector2(x, right)}
        color={PrimeColor.blue}
        {opacity}
        radius={0.085}
        shape="square"
      />
      <Point2D
        position={new Vector2(x, trapezium)}
        color={PrimeColor.darkGreen}
        {opacity}
        shape="triangle"
      />
  {/each}

  {@const hX = Math.log10(h)}
  {@const opacity = animationOn ? 1 : 0.5}

    <Point2D
      position={new Vector2(hX, Math.log10(errorsDraggable['left']))}
      color={PrimeColor.orange}
      {opacity}
      shape="circle"
    />
    <Point2D
      position={new Vector2(hX, Math.log10(errorsDraggable['right']))}
      color={PrimeColor.blue}
      {opacity}
      shape="square"
      radius={0.085}
    />
    <Point2D
      position={new Vector2(hX, Math.log10(errorsDraggable['trapezium']))}
      color={PrimeColor.darkGreen}
      {opacity}
      shape="triangle"
    />
</Canvas2D>
