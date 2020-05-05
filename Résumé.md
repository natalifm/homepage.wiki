# Résumé

_If you want to create a resume like this, use **[VolodumurKushir stylesheet](https://github.com/volodymyr-kushnir/volodymyrkushnir.com/wiki/R%C3%A9sum%C3%A9#head)**_

This document explains how HTML, CSS, and a bit of JavaScript were used to create a web page with a résumé in it. Keep in mind that most technical decisions were made to get 100 points in [Lighthouse](https://developers.google.com/web/tools/lighthouse/)'s Performance, Progressive Web App, Accessibility, Best Practices, and SEO audits. Hence, as much as possible is inlined, everything else is cached by both browser itself (via a service worker) and GitHub Pages CDN (even though max-age there is only 10 minutes), some elements have attributes that aren't commonly used (like ARIA-labels, sadly), and the whole document tries to be very semantic (e.g. `<h1>` _element would be the most important one, not the biggest one_). Okay, go — start with **index.html.** It's allowed to have one `<head>` element, followed by one `<body>` element, right?

## `<head>`
It includes `<meta>` and `<link>` tags that can be better understood by looking at the source code of _index.html_ and using an excellent **HEAD** for reference.

```
<head>
    <meta charset="UTF-8"/>
    <title>DONALD TRUMP &mdash; Résumé</title>
    <meta name="description" content="My very own personal website.">
    <meta name="subject" content="This is just a résumé.">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta name="theme-color" content="white">
    <meta property="og:description"
          content="&mdash; Hello! I'm the most successful person ever to run for the presidency, by far. Nobody's ever been more successful than me.">
    <meta property="og:locale" content="en_US">
    <meta property="og:title" content="Donald Tramp &mdash; Résumé">
    <meta property="og:type" content="website">
    <link rel="stylesheet" href="assets/css/base.css">
    <link rel="stylesheet" href="assets/css/style.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.11.2/css/all.css">
    <link rel="shortcut icon" type="image/png" href="assets/images/donalt_logo.png">
    <link rel="me" href="https://www.fb.com/DonaldTrump" type="text/html">
    <link rel="me" href="realDonaldTrump@whitehouse.gov">
    <link rel="me" href="https://twitter.com/realDonaldTrump" type="text/html">
    <link rel="me" href="https://www.instagram.com/realDonaldTrump/" type="text/html">
</head>
```
## `<body>`
In this particular case `<body>` consists of `<header>`, `<main>`, `<footer>`, and `<script>`. Only <main> tag is required (it renders the actual résumé), whereas everything else is optional and may or may not be included on the page depending on the developer's choice, e.g.

## `<main>`
It all starts with the main container which wraps the `article` block that is positioned in the center of the screen so that left, right, and top margins are equal. It may have one or many `.page` blocks. The page will have a frame of a specific color if its `style` attribute includes `border-color` property. Pages will reduce their width and padding relative to the browser viewport width.

```
<main>
  <article>
    <div class="page" style="border-color: midnightblue;">
      <!-- Content -->
    </div>
  </article>
</main>
```

## Content
Content can be structured using the .grid, which is based on the [16 column grid implementation](https://cdn.jsdelivr.net/npm/semantic-ui@2.4.2/dist/components/grid.css) from the excellent [Semantic UI](https://semantic-ui.com/) framework. Grid consists of `.rows` and `.columns`, as expected. **Rows** are groups of columns that are aligned horizontally. Rows can either be explicit, marked with an additional `.row` element, or _implicit_, automatically occurring when no more space is left in a previous row. **Columns** divide horizontal space into indivisible units. All columns in a grid must specify their width as a proportion of the total available row width, e.g. `.four``.wide`, `.eleven.wide`, etc.

`.stackable` grids will stack their columns on top of each other on mobile devices. .divider is useful to visually separate stacked columns. `.mobile.only` grids, rows, or columns would be visible only on mobile devices. .center.aligned grids, rows, or columns will attempt to center their content. There're no `.left.aligned` or `.right.aligned` classes, because everything is aligned to the left by default, and aligning to the right is almost never a good idea. Grids can be nested.

```
<div class="stackable grid">
  <div class="row">
    <div class="three wide center aligned column">
      <!-- Avatar -->
    </div>
    <div class="thirteen wide column">
      <div class="stackable grid">
        <div class="sixteen wide column">
          <!-- Name, job, contacts -->
        </div>
        <div class="sixteen wide mobile only column">
          <div class="divider"></div>
        </div>
        <div class="sixteen wide column">
          <!-- Intro -->
        </div>
      </div>
    </div>
  </div>
  <div class="row">
    <div class="sixteen wide column">
      <div class="fat divider"></div>
    </div>
  </div>
  <div class="row">
    <div class="ten wide column">
      <!-- Experience -->
    </div>
    <div class="six wide column">
      <!-- Languages -->
      <!-- Skills -->
      <!-- Character -->
      <!-- Likes -->
      <!-- Dislikes -->
      <!-- Wants -->
      <!-- Education -->
      <!-- Articles -->
    </div>
  </div>
</div>
```
## `<footer>`
## `<script>`