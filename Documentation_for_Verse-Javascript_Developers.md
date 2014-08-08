To build verse-javascript library it is necessary to type following commands:

```bash
git clone git@github.com:verse/verse-javascript.git 
cd verse-javascript
npm install
bower install
```

When you want to hack the library, then it is wise to run [Grunt](http://gruntjs.com/):

```bash
grunt watch
```

To test communication with Verse server copy `./src/app_example.js` to `./src/app.js`. Modify this file and open `./index.html` in web browser.