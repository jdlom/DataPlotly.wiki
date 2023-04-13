Welcome to the DataPlotly wiki!


# Export to many format_data.
https://stackoverflow.com/questions/74796936/plotly-toimage-send-the-image-to-server-instead-of-triggering-a-browser-file

```js
const layout = {}
const btnCapture = {
  name: 'send image',
  icon: Plotly.Icons.camera,
  direction: 'up',
  click: async(gd) => {
    const imgBase64 = await Plotly.toImage(gd, {
      width: 300,
      height: 300
    })
    console.log('do something with image', imgBase64)
    console.log(Plotly.Icons)
  }
}
const config = {
  modeBarButtonsToAdd: [btnCapture],
  modeBarButtonsToRemove: ['toImage']
}


Plotly.newPlot('myDiv', [{
  x: [1, 2, 3, 4],
  y: [10, 15, 13, 17],
  mode: 'markers',
}], layout, config)
```

# Ajout custom js
https://stackoverflow.com/questions/51401903/inject-custom-javascript-callbacks-into-my-plot-ly-code-within-a-jupyter-noteboo

https://plotly.com/javascript/plotlyjs-events/