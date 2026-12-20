# Composants tiers

## pico.js — détection de visages

Les fichiers `pico.js` et `facefinder.bin` servent uniquement au bouton « Détecter les visages ». Ils sont fournis dans ce dépôt, sans modification, et chargés depuis le site lui-même : aucun appel vers un autre serveur.

- `pico.js` : moteur de détection par Nenad Markuš, <https://github.com/nenadmarkus/picojs>.
- `facefinder.bin` : cascade de détection de visages pré-entraînée issue du dépôt <https://github.com/nenadmarkus/pico> (fichier `rnt/cascades/facefinder`).
- Méthode : N. Markuš, M. Frljak, I. S. Pandžić, J. Ahlberg, R. Forchheimer, « Object Detection with Pixel Intensity Comparisons Organized in Decision Trees », <https://arxiv.org/abs/1305.4537>.

Licence du code (MIT) :

```
The MIT License

Copyright (c) 2013 Nenad Markus

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
```
