<script lang="ts">
  // For ease of creating the template applets
  import {
    AppletObject,
    ParameterizedFunctionFragment,
    Point
  } from '$lib/template/TemplateAppletObjects';
  import TemplateComponent from '$lib/template/TemplateComponent.svelte';
  import { PrimeColor } from '$lib/utils/PrimeColors';
  import { Vector2 } from 'three';
  import { ViewBox } from '$lib/d3/ViewBox';
  import { getLegend } from '$lib/template/ObjectFormulas';
  import { toLatexText } from '$lib/utils/FormatString';
  import type { AxisProps } from '$lib/d3/Axis.svelte';
  import Latex2D from '$lib/d3/Latex2D.svelte';
  import Canvas2D from '$lib/d3/Canvas2D.svelte';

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
  // choose one or none of the options below - if both are specified, view box will be used

  // (remove if unnecessary)

  // (remove if unnecessary)
  initialViewBox = new ViewBox(
    new Vector2(-4.5, -2.5), // bottom-left
    new Vector2(2.5, 9), // top-right
    0 // margin
  );

  // ####
  // AXIS
  // ####
  // here are the default settings for axis, you can change them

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
  const Vertex1 = new Vector2(-1, 2);
  const Vertex2 = new Vector2(-1, 8);
  const CoVertex1 = new Vector2(-3, 5);
  const CoVertex2 = new Vector2(1, 5);
  // assuming above are the true vertices and co-vertices, the next is
  const Center = Vertex2.clone().add(Vertex1).multiplyScalar(0.5);
  const x0 = Center.x;
  const y0 = Center.y;
  const SemiAxis1 = CoVertex2.clone().sub(Center);
  const SemiAxis2 = Vertex2.clone().sub(Center);
  const off = 0.5;
  function ParamX1(t: number): number {
    return x0 + SemiAxis1.x * Math.cos(t) + SemiAxis2.x * Math.sin(t);
  }
  function ParamY1(t: number): number {
    return y0 + SemiAxis1.y * Math.cos(t) + SemiAxis2.y * Math.sin(t);
  }
  const appletObjects: AppletObject[] = [
    new ParameterizedFunctionFragment(ParamX1, ParamY1, PrimeColor.blue, {
      tStart: 0,
      tEnd: 2 * Math.PI,
      legendText: toLatexText('Ellipse'),
      width: 0.08
    }),
    new Point(Vertex1, PrimeColor.red, {
      shape: 'circle',
      radius: 0.15
    }),
    new Point(Vertex2, PrimeColor.green, {
      shape: 'circle',
      radius: 0.15
    }),
    new Point(CoVertex1, PrimeColor.yellow, {
      shape: 'triangle',
      radius: 0.15
    }),
    new Point(CoVertex2, PrimeColor.cyan, {
      shape: 'triangle',
      radius: 0.15
    })
  ];
</script>

<Canvas2D
  legendItems={getLegend(appletObjects)}
  {initialViewBox}
  labels={{ xLabel: xAxisLabel ?? undefined, yLabel: yAxisLabel ?? undefined }}
  {axis}
  {scaleX}
  {scaleY}
>
  <Latex2D
    latex="V_1"
    position={Vertex1}
    alignX="center"
    alignY="center"
    offset={new Vector2(0, -off)}
    background={PrimeColor.white + PrimeColor.opacity(0.5)}
    color={PrimeColor.red}
    fontSize={1.3}
  />
  <Latex2D
    latex="V_2"
    position={Vertex2}
    alignX="center"
    alignY="center"
    offset={new Vector2(0, off)}
    background={PrimeColor.white + PrimeColor.opacity(0.5)}
    color={PrimeColor.green}
    fontSize={1.3}
  />
  <Latex2D
    latex="W_1"
    position={CoVertex1}
    alignX="right"
    alignY="center"
    offset={new Vector2(-off / 2, 0)}
    background={PrimeColor.white + PrimeColor.opacity(0.5)}
    color={PrimeColor.yellow}
    fontSize={1.3}
  />
  <Latex2D
    latex="W_2"
    position={CoVertex2}
    alignX="left"
    alignY="center"
    offset={new Vector2(off / 2, 0)}
    background={PrimeColor.white + PrimeColor.opacity(0.5)}
    color={PrimeColor.cyan}
    fontSize={1.3}
  />
  <TemplateComponent objects={appletObjects} />
</Canvas2D>
