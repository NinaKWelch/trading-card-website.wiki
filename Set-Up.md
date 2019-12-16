## Prerequisites

- NodeJS
- npm
- [GulpJS](https://gulpjs.com/)

## Template

- [Startbootstrap Bare](https://github.com/BlackrockDigital/startbootstrap-bare)

1. Run `npm install startbootstrap-bare` to get the template flies

2. User the contents of _startbootstrap-bare_ folder as the basis for the project

3. Navigate to the project root folder and run `npm install` to install dependencies

4. Run `npm outdated` to see if all dependencies are up to date and update or upgrade if necessary

5. Run `python -m SimpleHTTPServer 8080` (for Python versions 2x) to view the template at localhost:8080

## Tools

- [W3C Markup Validator](https://validator.w3.org/)
- [Prettify HTML](https://www.browserling.com/tools/html-prettify)
- [W3C CSS Validator](https://jigsaw.w3.org/css-validator)
- [Autoprefixer](https://autoprefixer.github.io/)
- [Prettify CSS](https://www.browserling.com/tools/css-prettify)
- [Link Checker](https://validator.w3.org/checklink)
- [Unicorn](https://validator.w3.org/unicorn/)
- [Web Platform Tests](https://web-platform-tests.org/)
- [JSHint](https://jshint.com/)

## GitHub Pages

Create a pull request to update gh-pages branch.

## Service Worker

- [Workbox](https://developers.google.com/web/tools/workbox/guides/get-started)

When updates are made to pre-cached files, go to github folder and run the [inject manifest command](https://developers.google.com/web/tools/workbox/guides/precache-files/cli).

## To Do

- include images that only load with http in img folder and update service worker
- Find a way to use [progressive loading](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Loading) for images - [lozad](https://github.com/ApoorvSaxena/lozad.js) is an option
- It may be better to save images to img file instead of external links
- Read [rendering performance](https://developers.google.com/web/fundamentals/performance/rendering/)

## Links

- [Developer Tools](https://w3c.github.io/developers/tools/#tools)