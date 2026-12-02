# SCCA Street Class Lookup
Look up the listed Street classes for a car by make, model, and year.

Hosted at [https://www.scca-classifier.com](https://www.scca-classifier.com)

## Build Status
[![Build Status](https://github.com/Bjorn248/scca_classifier/actions/workflows/build.js.yml/badge.svg)](https://github.com/Bjorn248/scca_classifier/actions/workflows/build.js.yml)

This project is a static lookup for Street class listings by car.

## Project Goals
* Completely static site, no backend server/API calls
* Written in vanilla HTML5, CSS, and Javascript - no heavy web frameworks (mainly so I can learn
web development)
* Is responsive so that it works seamlessly on mobile and desktop
* Provide a responsive make, model, and year lookup for listed Street classes

## Local Development
To run this project locally, simply start a local webserver to host the files.
I prefer this simple python server.
```
python -m http.server
```

## Build
Install the Node.js version specified by `package.json`, then run:
```
npm ci
npm run build
```
The build script requires a Linux or macOS shell.
