# 20th Century Studios website practice

A practice copy of the 20th Century Studios website, built by four students in 2020 with HTML, CSS, Bootstrap and jQuery.

> This is a school project. It is not connected to or endorsed by 20th Century Studios or Disney. The studio name, logo, film images and descriptions belong to their owners.

## Pages

- **Home** (`index.html`): featured films in a carousel and rows of posters.
- **Movies** (`movie.html`): all films, with buttons to filter by genre.
- **Film page** (`OfficialSite.html?movie=...`): details, trailer, videos and recommended films.

All three pages read film data from `20cenData.json`. The search box is only for show.

## Run it

The pages load a JSON file, so open them through a local server. With Python 3:

```sh
git clone https://github.com/pengpal/callme-20th-century-studios.git
cd callme-20th-century-studios
python3 -m http.server
```

Then open `http://localhost:8000`. Posters and videos load from the studio's servers and YouTube, so some may stop working.

## Team

[@pengpal](https://github.com/pengpal), [@fordntp](https://github.com/fordntp), [@cchulalak](https://github.com/cchulalak), [@DevJubjang](https://github.com/DevJubjang)
