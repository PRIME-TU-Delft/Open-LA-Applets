<script lang="ts">
  // For ease of creating the template applets
  import {
    AppletObject,
    Polygon,
    Text,
    FunctionFragment
  } from '$lib/template/TemplateAppletObjects';
  import TemplateComponent from '$lib/template/TemplateComponent.svelte';
  import { PrimeColor } from '$lib/utils/PrimeColors';
  import { Vector2 } from 'three';
  import { ViewBox } from '$lib/d3/ViewBox';
  import type { AxisProps } from '$lib/d3/Axis.svelte';
  import { getLegend } from '$lib/template/ObjectFormulas';
  import CanvasGrid from '$lib/common/CanvasGrid.svelte';
  import GridCanvas2D from '$lib/common/GridCanvas2D.svelte';

  let initialViewBox: ViewBox | undefined;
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
  initialViewBox = new ViewBox(
    new Vector2(-0.5, -4.1), // bottom-left
    new Vector2(8.5, 8.5), // top-right
    0 // margin
  );

  // ####
  // AXIS
  // ####
  // here are the default settings for axis, you can change them

  // (remove if unnecessary)
  axis = {
    showOrigin: false,
    showAxisNumbersX: false,
    showAxisNumbersY: false,
    logarithmicX: false,
    logarithmicY: false,
    skipX: 0,
    skipY: 0,
    showAxisX: true,
    showAxisY: true,
    showGridLinesX: true,
    showGridLinesY: true
  };

  // ##############
  // APPLET OBJECTS
  // ##############
  const N = 29;
  const M = 2;

  const func = (x: number) => 6 / (x ** 2 + 4) + 6 * Math.exp(-0.5 * (x - 1));

  // Make the squares and rectangles
  const { Rectangles, Centers } = $derived.by(() => {
    const Rectangles: Vector2[][] = [];
    const Centers: Vector2[] = [];
    for (let n = M + 1; n <= N; n++) {
      const newPoly: Vector2[] = [
        new Vector2(n, 0),
        new Vector2(n + 1, 0),
        new Vector2(n + 1, func(n)),
        new Vector2(n, func(n))
      ];
      Rectangles.push(newPoly);
      Centers.push(new Vector2(n + 0.5, func(n)));
    }

    return { Rectangles, Centers };
  });

  const appletObjects: AppletObject[] = $derived.by(() => {
    const appletObjects: AppletObject[] = [];
    Rectangles.forEach((poly, ip) => {
      const newPoly: Vector2[] = [];
      poly.forEach((point) => {
        newPoly.push(point.clone().add(new Vector2(-1, 0)));
      });
      if (ip == 1) {
        appletObjects.push(
          new Polygon(newPoly, PrimeColor.blue, {
            fillStyle: 'full',
            fillColor: PrimeColor.blue + PrimeColor.opacity(0.15),
            width: 1
          })
        );
      } else {
        appletObjects.push(
          new Polygon(newPoly, PrimeColor.blue, {
            fillStyle: 'full',
            fillColor: PrimeColor.blue + PrimeColor.opacity(0.15),
            width: 1
          })
        );
      }
    });
    appletObjects.push(
      new FunctionFragment(func, PrimeColor.darkGreen, {
        width: 0.04,
        domain: { xMin: 0 },
        stepSize: 0.01,
        integral: {
          xLeft: M,
          xRight: N + 1,
          isDashed: true,
          legendText: '\\int_{M}^{\\infty}f(x)\\,dx',
          color: PrimeColor.yellow
        }
      })
    );
    Centers.forEach((point, pi) => {
      if (pi < 2) {
        let subScript = 'M' + '\\!+\\!' + (pi + 1).toFixed(0);
        appletObjects.push(
          new Text(
            'a_{' + subScript + '}',
            point.clone().add(new Vector2(-1, -0.25)),
            PrimeColor.black,
            { alignX: 'center', alignY: 'top' }
          )
        );
      }
    });
    for (let i = 0; i < 2; i++) {
      let show = 'M';
      if (i > 0) {
        show += '\\!+\\!' + i.toFixed(0);
      }
      appletObjects.push(
        new Text(show, new Vector2(i + M, -0.25), PrimeColor.black, { alignX: 'center' })
      );
    }
    appletObjects.push(
      new Polygon(
        [
          new Vector2(1.5, -1),
          new Vector2(6.5, -1),
          new Vector2(6.5, -2.55),
          new Vector2(1.5, -2.55)
        ],
        PrimeColor.orange,
        { fillColor: PrimeColor.white, fillStyle: 'full' }
      )
    );
    appletObjects.push(
      new Text(
        'R_M\\leq\\int_{M}^{\\infty}f(x)\\,dx',
        new Vector2(4, -3.55 / 2),
        PrimeColor.black,
        { alignX: 'center', alignY: 'center' }
      )
    );
    return appletObjects;
  });

  const appletObjects2: AppletObject[] = $derived.by(() => {
    const appletObjects: AppletObject[] = [];
    Rectangles.forEach((poly, ip) => {
      if (ip == 0) {
        appletObjects.push(
          new Polygon(poly, PrimeColor.blue, {
            fillStyle: 'full',
            fillColor: PrimeColor.blue + PrimeColor.opacity(0.15),
            width: 1,
            legendText: 'R_M=\\sum_{n=M+1}^{\\infty}a_{n}'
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
    appletObjects.push(
      new FunctionFragment(func, PrimeColor.darkGreen, {
        width: 0.04,
        domain: { xMin: 0 },
        stepSize: 0.01,
        integral: {
          xLeft: M + 1,
          xRight: N + 1,
          isDashed: true,
          legendText: '\\int_{M+1}^{\\infty}f(x)\\,dx',
          color: PrimeColor.pink
        }
      })
    );
    Centers.forEach((point, pi) => {
      if (pi < 2) {
        let subScript = 'M';
        if (pi > 0) {
          subScript += '\\!+\\!' + pi.toFixed(0);
        }
        appletObjects.push(
          new Text(
            'a_{' + subScript + '}',
            point.clone().add(new Vector2(0, 0.25)),
            PrimeColor.black,
            { alignX: 'center', alignY: 'bottom' }
          )
        );
      }
    });
    for (let i = 0; i < 2; i++) {
      let show = 'M';
      if (i > 0) {
        show += '\\!+\\!' + i.toFixed(0);
      }
      appletObjects.push(
        new Text(show, new Vector2(i + 2, -0.25), PrimeColor.black, { alignX: 'center' })
      );
    }
    appletObjects.push(
      new Polygon(
        [
          new Vector2(1.5, -1),
          new Vector2(6.5, -1),
          new Vector2(6.5, -2.55),
          new Vector2(1.5, -2.55)
        ],
        PrimeColor.orange,
        { fillColor: PrimeColor.white, fillStyle: 'full' }
      )
    );
    appletObjects.push(
      new Text(
        '\\int_{M+1}^{\\infty}f(x)\\,dx\\leq R_M',
        new Vector2(4, -3.55 / 2),
        PrimeColor.black,
        { alignX: 'center', alignY: 'center' }
      )
    );
    return appletObjects;
  });
</script>

<CanvasGrid
  columns={2}
  rows={1}
  legendItems={[getLegend(appletObjects)[0], ...getLegend(appletObjects2)]}
  legendFormulaPosition="top-center"
>
  <GridCanvas2D {initialViewBox} {axis}>
    <TemplateComponent objects={appletObjects} />
  </GridCanvas2D>

  <GridCanvas2D {initialViewBox} {axis}>
    <TemplateComponent objects={appletObjects2} />
  </GridCanvas2D>
</CanvasGrid>
