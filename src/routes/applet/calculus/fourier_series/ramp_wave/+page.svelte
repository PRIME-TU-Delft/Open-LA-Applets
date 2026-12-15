<script lang="ts">
  // For ease of creating the template applets
  import { AppletObject, FunctionFragment } from '$lib/template/TemplateAppletObjects';
  import TemplateComponent from '$lib/template/TemplateComponent.svelte';
  import { PrimeColor } from '$lib/utils/PrimeColors';
  import { Vector2 } from 'three';
  import { ViewBox } from '$lib/d3/ViewBox';
  import type { AxisProps } from '$lib/d3/Axis.svelte';
  import CanvasGrid from '$lib/common/CanvasGrid.svelte';
  import GridCanvas2D from '$lib/common/GridCanvas2D.svelte';
  import { LegendItem } from '$lib/utils/Legend';

  let initialViewBox: ViewBox | undefined;
  let xAxisLabel: string | undefined;
  let yAxisLabel: string | undefined;
  let axis: AxisProps | undefined;

  // ########################
  // TUTORIAL / DOCUMENTATION
  // ########################
  // https://docs.openla.ewi.tudelft.nl/?path=/docs/tutorials-tutorial-template--docs
  // on this page you can find documentation for the template objects and a tutorial on using them

  // ###############
  // CAMERA SETTINGS
  // ###############

  // (remove if unnecessary)
  initialViewBox = new ViewBox(
    new Vector2(-5, -2), // bottom-left
    new Vector2(5, 4), // top-right
    0.5 // margin
  );
  const initialViewBox2 = new ViewBox(
    new Vector2(-5, -3), // bottom-left
    new Vector2(5, 3), // top-right
    0.5 // margin
  );

  // ####
  // AXIS
  // ####
  // here are the default settings for axis, you can change them

  // (remove if unnecessary)
  axis = {
    showOrigin: false,
    showAxisNumbersX: true,
    showAxisNumbersY: true,
    logarithmicX: false,
    logarithmicY: false,
    skipX: 0,
    skipY: 0
  };

  // #####
  // SCALE
  // #####
  // All child components (functions, points, lines, etc.) will auto-scale accordingly.
  // Example: scaleX={2} means 1 unit in world space = 2 display units on the x-axis.
  // Formulas and positions should be written in display (mathematical) space.
  let scaleX = 1;
  let scaleY = 1;

  // ###########
  // AXIS LABELS
  // ###########

  // (remove if unnecessary)
  xAxisLabel = 'x';
  yAxisLabel = 'y';

  // ##############
  // APPLET OBJECTS
  // ##############
  function FunctionF(x: number): number {
    if (x < -2) {
      return FunctionF(x + 4);
    } else if (x < 0) {
      return 0;
    } else if (x <= 2) {
      return x;
    } else {
      return FunctionF(x - 4);
    }
  }
  function DerivativeF(x: number): number {
    if (x < -2) {
      return DerivativeF(x + 4);
    } else if (x < 0) {
      return 0;
    } else if (x < 2) {
      return 1;
    } else {
      return DerivativeF(x - 4);
    }
  }

  const baseWidth = 0.12;

  const start = -30;
  const end = 30;
  const prevent = baseWidth / 2;

  const appletObjects: AppletObject[] = [];
  const appletObjects2: AppletObject[] = [];
  for (let i = start; i < end; i = i + 4) {
    appletObjects.push(
      new FunctionFragment(FunctionF, PrimeColor.blue, {
        domain: { xMin: i + prevent, xMax: i + 4 - prevent },
        width: baseWidth
      })
        .addIncludedPoints(new Vector2(i, 0), undefined, 1.5 * baseWidth)
        .addGaps(new Vector2(i + 4, 2), undefined, 1.5 * baseWidth)
    );
    appletObjects2.push(
      new FunctionFragment(DerivativeF, PrimeColor.orange, {
        domain: { xMin: i + prevent, xMax: i + 2 - prevent },
        width: baseWidth
      })
        .addGaps(new Vector2(i, 0), undefined, 1.5 * baseWidth)
        .addGaps(new Vector2(i + 2, 0), undefined, 1.5 * baseWidth)
    );
    appletObjects2.push(
      new FunctionFragment(DerivativeF, PrimeColor.orange, {
        domain: { xMin: i + 2 + prevent, xMax: i + 4 - prevent },
        width: baseWidth
      })
        .addGaps(new Vector2(i, 1), undefined, 1.5 * baseWidth)
        .addGaps(new Vector2(i + 2, 1), undefined, 1.5 * baseWidth)
    );
  }

  const legendItems: LegendItem[] = [
    new LegendItem('f(x)', PrimeColor.blue),
    new LegendItem("f'(x)", PrimeColor.orange)
  ];
</script>

<CanvasGrid columns={1} rows={2} {legendItems} legendFormulaPosition="center-right">
  <GridCanvas2D
    {initialViewBox}
    labels={{ xLabel: xAxisLabel ?? undefined, yLabel: yAxisLabel ?? undefined }}
    {axis}
    {scaleX}
    {scaleY}
  >
    <TemplateComponent objects={appletObjects} />
  </GridCanvas2D>

  <GridCanvas2D
    initialViewBox={initialViewBox2}
    labels={{ xLabel: xAxisLabel ?? undefined, yLabel: yAxisLabel ?? undefined }}
    {axis}
    {scaleX}
    {scaleY}
  >
    <TemplateComponent objects={appletObjects2} />
  </GridCanvas2D>
</CanvasGrid>
