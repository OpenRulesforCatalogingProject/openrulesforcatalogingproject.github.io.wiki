The Open Rules for Cataloging is an open and freely available standard. As such, the ORC Core Committee has chosen to use fonts licensed under the [Open Font License](https://scripts.sil.org/cms/scripts/page.php?site_id=nrsi&id=OFL).

If the following preferred fonts are not available, your local system will default to other suitable fonts.

# Text font

ORC is using [Noto Sans](https://fonts.google.com/noto/specimen/Noto+Sans) to display ORC text. Noto Sans provides extensive language support and is highly readable.

# Example font

ORC is using [Noto Serif](https://fonts.google.com/noto/specimen/Noto+Serif) to display ORC examples Noto Serif provides extensive language support and distinguishes between easily confused letterforms such as lowercase L and uppercase I. 

# Coding

The following code has been added to the _includes/head/custom.html file: 

```
https://fonts.googleapis.com/css2?family=Noto+Sans&family=Noto+Serif
```

The font names have also been added to the system typefaces in _sass/minimal-mistakes/_variables.scss:

```
$serif: "Noto Serif", ...
$sans-serif: "Noto Sans", ...
```
