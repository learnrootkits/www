<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
    <img alt="Learn Rootkits: build a Linux kernel rootkit, then learn to catch it." src="assets/banner-light.png">
  </picture>
</h1>

<p>
  <a href="https://learnrootkits.com"><b>Home</b></a>
  &nbsp;·&nbsp;
  <a href="https://book.learnrootkits.com"><b>The book</b></a>
  &nbsp;·&nbsp;
  <a href="https://rootkitlings.com"><b>Exercises</b></a>
</p>

The landing page for [learnrootkits.com](https://learnrootkits.com), the home of
The Rootkit Book and Rootkitlings. It is one screen of plain HTML and CSS, with
nothing to install or build.

## Run it locally

Open `public/index.html` in a browser, or serve the folder with any static server:

```console
$ python3 -m http.server -d public
```

Everything is in `public/`: `index.html`, `style.css`, the fonts, and `card.png`,
the preview image other sites show for a link. The two drawings are inline SVG in
`index.html`.

## License

The text and drawings are under [CC BY-SA 4.0](LICENSE).
The code is under the [GPL, version 2 or later](LICENSE-CODE).
The font, Figtree, is under the [SIL Open Font License](public/fonts/OFL.txt).
