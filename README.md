# pulse-films

Celebration films for the Pulse Music Board album rankdown games. Each file
here is a built artifact, served to the game pages through jsDelivr at a
fixed version tag. The source is kept privately; please do not open issues
or pull requests.

| File | Album | Needs |
|---|---|---|
| `mc1994.min.js` | Merry Christmas (1994): "Top of the Tree" | three.js r160 loaded first (global `THREE`) |

Usage, from the page:

```js
var film = PulseFilms.mc1994({ name: 'Member', no1: 'O Holy Night', last: 'Silent Night', onDone: function (r) {} });
film.ready.then(...);          // prepare while the member ranks
film.setBallot({ no1, last }); // at lock-in
film.warm();                   // as the save goes out (optional, play() does it too)
film.play();                   // after the ballot is saved
```

The film is silent, skippable, adapts its quality to the device, and hands
back to the page (`onDone` with `aborted: true`) if a device cannot run it.
