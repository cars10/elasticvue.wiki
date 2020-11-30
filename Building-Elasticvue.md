If you want to build elasticvue you have to setup the repository:

```bash
# clone
git clone https://github.com/cars10/elasticvue.git
cd elasticvue

# checkout branch
git checkout master # or develop

# install dependencies
yarn install
```

Then you can build your preferred version of elasticvue.

## Browser extensions

To build the browser extensions for chrome/edge (2020) you have to run:

```bash
yarn build_browser_extensions
```

This will create create a zip file in `./artifacts`, for example `elasticvue-0.30.1-chrome.zip`. You can directly install this file in chrome/edge (2020).

If you need the firefox extension you have to install [web-ext](https://extensionworkshop.com/documentation/develop/getting-started-with-web-ext) before running the above task, if `web-ext` is installed it will also create a file called `elasticvue-0.30.1.zip` that you can install in firefox. 

## Docker image

## Web version (for self hosting)