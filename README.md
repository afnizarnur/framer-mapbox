<div align="center">
  <img src=".github/icon.svg" width="90" alt="">
  <h1>Framer Mapbox</h1>
  <p>A live Mapbox map inside a Framer prototype.</p>
  <p><a href="https://docs.mapbox.com/mapbox-gl-js/">Mapbox GL JS</a></p>
</div>

## Install

It was made in Framer Classic, which has been retired, but it still opens in a browser:

```bash
python3 -m http.server 8000
```

Then go to `http://localhost:8000`.

> [!NOTE]
> The Mapbox token in the code no longer works. Put your own in `myAccessToken`, in `app.coffee`, to see the map.

## Use

The map flies to the National Monument in Jakarta and drops a blue marker there. Change `center` and the marker position to use another place.

## Develop

The prototype is in `app.coffee`. The `framer` folder holds the Framer files it needs to run. To update Mapbox, run `npm install` and rebuild the modules in Framer Classic.

## License

© [Afnizar Nur Ghifari](https://afnizarnur.com)
