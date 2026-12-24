# Solar explorer

An animated trip through the solar system, from Mercury to Pluto, made with only HTML and CSS. There is no JavaScript: hidden radio buttons hold the state, and CSS sibling selectors move the camera between planets.

Live page: https://lekhanpro.github.io/Solar_system3/

## Using it

- Pick a planet from the menu, or click the next planet in the distance.
- **Read more** opens a panel about the planet. **Back** closes it.
- From the keyboard, use the arrow keys to change planet. Press Tab to reach **Read more**, Space to open the panel, and an arrow key to close it.

## Running it

Open `index.html` in a browser. There is nothing to install or build. The Montserrat font and the pictures in the Earth, Saturn and Pluto panels load from other sites, so they need an internet connection.

## Files

| Path | Contents |
| --- | --- |
| `index.html` | Menu, planets, moons and the text panels |
| `style.css` | Layout, 3D transforms and animation |
| `images/planets/` | Surface textures |
| `images/moons/` | Moon images |
| `images/panels/` | Pictures in the Read more panels |

## Credits

- The design is based on a CodePen by Jamie Coulter: https://codepen.io/jcoulterdesign/pen/ZxXbeP
- Planet textures except Pluto, plus the Moon and Nereid: [Solar System Scope](https://www.solarsystemscope.com/textures/), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), resized and cropped. Mercury uses their fictional Makemake texture for its colour. Nereid uses their fictional Haumea texture, because no detailed photo of Nereid exists.
- Pluto: NASA / Johns Hopkins University Applied Physics Laboratory / Southwest Research Institute, public domain, cropped.
- The other moons, and the pictures in the Mercury, Venus, Mars, Jupiter, Uranus and Neptune panels: public domain NASA images from Wikimedia Commons, cropped. The Ganymede image was edited by Commons user PlanetUser.
