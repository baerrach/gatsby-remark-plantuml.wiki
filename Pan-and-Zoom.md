SVG doesn't have a native component for pan and zoom features.

You can use any svg pan and zoom component from the internet and bundle it with your gatsby website.

This example uses https://github.com/ariutta/svg-pan-zoom

## Install packages
```
npm install --save svg-pan-zoom
```

## Edit your page renderer

This is normally `blogs` or whatever page template your page will be rendered by. Edit the file and add the code to wrap svgs:

### Import svg pan and zoom component

```
import svgPanZoom from 'svg-pan-zoom';
```

### In the render function

Use a React Effect to wrap all `svg`s on the page after its finished rendering.

```
  useEffect(() => {
    if (!document) {
      return
    }
    // Enable SVG Pan Zoom on ALL svg elements
    const elements = document.getElementsByTagName('svg');
    for (const element of elements) {
      svgPanZoom(element, {
        zoomEnabled: true,
        controlIconsEnabled: true,
        fit: true,
        center: true,
      })
    }
  });
```