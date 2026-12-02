# Contributing
First of all, thank you for your interest in this project! It is a large undertaking and I appreciate
all the help and feedback I can get.

## Styleguide
This project has an `.eslintrc.yml` file that defines the style standards for the project. Please use
eslint when editing to ensure that there are no style issues.
One item of note is dangling commas. We want dangling commas. This cleans up git diffs and makes
copy/pasting within the code much easier.

## Repo Layout
All website code is stored in `src`. `templates/common.js.tmpl` mirrors the generated class lookup
data in `src/common.js`.

```
src
├── a
│   ├── index.html
├── common.js
├── favicon.ico
├── index.html
└── styles.css
templates
└── common.js.tmpl
```

The `a/index.html` page contains the vehicle lookup and Street class list. `subclassMap` provides
class labels, and `allSoloCars` maps each vehicle to its listed classes.

## Fixing a class/year issue
All makes, models, years, and listed classes are stored in `allSoloCars` in both
`src/common.js` and `templates/common.js.tmpl`. Keep the lookup data consistent in both files.

Adjusting the classing for a car should be as simple as finding it and fixing the array that defines
its classes.

## Sorting allSoloCars
The website displays the makes, models, years, etc of the cars in allSoloCars in the order that they
appear. This means that we currently need to "offline sort" this. I have used the `sort.js` file in
the repo root in the past to do this. You also need to uncomment the line with

```javascript
module.exports = {allSoloCars};
```

so that sort.js can load the `allSoloCars` object. After running it through sort.js, I've used a
combination of vim and the python version of [jsbeautify](https://github.com/beautify-web/js-beautify)
to wrangle the js into something nice with a minimal diff
to the current `common.js`. You probably won't have to worry about sorting, but in case you were
curious, or had suggestions for how to improve this, I thought I'd share my current process. This
isn't something that happens often, so the fact that it's a bit tedious currently isn't _too_ bad.

### Generate the file
```
node sort.js > sorted.js
```

### Make it valid js
Add `const allSoloCars =` to the beginning and `;` to the end to make it 'valid' js.

### Use single quotes
```
:%s/"/'/g
```

### Restore trailing commas
```
:%s/\]\n/],\r/g
:%s/\}\n/},\r/g
```

### Beautify
```
js-beautify -d -j -s 2 sorted.js > pretty_sorted.js
```

Then you can copy the contents of pretty_sorted.js into src/common.js, replacing the allSoloCars constant.

### Clean Up
Delete the extra js files you made along the way and check the git diff to make sure the changes are
as you expect.
