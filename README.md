<div align="center">

<img src="icon.svg" alt="" width="112">

# 20th Century Studios website practice

A practice copy of the 20th Century Studios website, built by four students in 2020.

`HTML` `CSS` `JavaScript` `Bootstrap 4` `jQuery`

</div>

<img src="preview.png" alt="The Movies page with genre filters and a grid of film posters" width="100%">

> This is a school project. It is not connected to or endorsed by 20th Century Studios or Disney. The studio name, logo, film images and descriptions belong to their owners.

## Quick start

The pages load a JSON file, so open them through a local server. With Python 3:

```sh
git clone https://github.com/pengpal/callme-20th-century-studios.git
cd callme-20th-century-studios
python3 -m http.server
```

Then open `http://localhost:8000`.

## How it works

There is no backend. All 122 films live in `20cenData.json`, and each page loads that file and builds its HTML from it.

```
index.html           featured films in a carousel, rows of posters
movie.html           every film, sorted by title, with genre filters
OfficialSite.html    one page for any film
20cenData.json       titles, posters, trailers, cast, genres
```

The film page is a single template. It reads the title from the URL and finds the matching film:

```js
const movieName = new URLSearchParams(window.location.search).get('movie');
var movie = data.find(e => e.title.toLowerCase() === movieName.toLowerCase());
```

Adding a film means adding one object to the JSON file. No new page is needed.

## Known issues

- Posters and videos load from the studio's servers and YouTube, so some may stop working.

## Team

[@pengpal](https://github.com/pengpal), [@fordntp](https://github.com/fordntp), [@chayanpx](https://github.com/chayanpx), [@JubjangDevper](https://github.com/JubjangDevper)

<br>

<a href="https://github.com/pengpal#gh-light-mode-only"><img src="https://raw.githubusercontent.com/pengpal/pengpal/main/art/headers/callme-20th-century-studios-light.svg" alt="Back to pengpal's profile"></a>
<a href="https://github.com/pengpal#gh-dark-mode-only"><img src="https://raw.githubusercontent.com/pengpal/pengpal/main/art/headers/callme-20th-century-studios-dark.svg" alt="Back to pengpal's profile"></a>
