# Grinčo trukdis Nr. 1: klampios pusnys

Kalėdinis naršyklės žaidimas Klaipėdos senamiestyje prie piliavietės (Priešpilio g. 2).
Grinčas supustė sniegą ant gatvių: **pusnių zonose veikėjas juda dvigubai lėčiau.**

## Kaip žaisti
Atsidaryk `index.html` naršyklėje. Surink 5 dovanas ir nunešk prie eglutės Teatro aikštėje.
Valdymas: rodyklės / WASD, telefone – laikyk pirštą ten, kur nori eiti.

## Kaip veikia lėtinimas
```js
function inDrift(x, y) {
  return drifts.some(d => ((x - d.x) / d.rx) ** 2 + ((y - d.y) / d.ry) ** 2 <= 1);
}
const speed = BASE * (inDrift(p.x, p.y) ? 0.5 : 1);
```

## GitHub Pages
Settings → Pages → Branch: `main`, folder `/ (root)` – žaidimas bus pasiekiamas internete.
