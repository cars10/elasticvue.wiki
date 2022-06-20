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

If you need the firefox extension you have to install [web-ext](https://extensionworkshop.com/documentation/develop/getting-started-with-web-ext) before running the above task. If `web-ext` is installed it will also create a file called `elasticvue-0.30.1.zip` that you can install in firefox. 

## Docker image

You can directly use the included `Dockerfile` to build the docker image:

```bash
# building
docker build -t elasticvue .

# running
docker run -p 8080:8080 elasticvue
```

### Cross compile docker multiarch image

To build the arm images while on amd64 we can use `buildx`.

1. Install qemu (for arch: `pacman -S qemu-arch-extra`)
2. Create your buildx builder

```bash
docker buildx create --name mybuilder
docker buildx use mybuilder
docker buildx inspect --bootstrap
```

3. Install qemu emulators

```bash
docker run -it --rm --privileged tonistiigi/binfmt --install all
```

4. Build (make sure to use the `Dockerfile_multiarch` dockerfile for improved build times)

```bash
docker buildx build --platform linux/amd64,linux/arm64,linux/arm/v7 -t elasticvue -f Dockerfile_multiarch .
```

## Web version (for self hosting)

You can check the `Dockerfile` to see how you can host elasticvue. But to build the `dist` folder simply run:

```bash
yarn build
```

## Desktop app (beta)

Elasticvue uses [tauri](https://tauri.studio/) to create the desktop application.

1. [Install rust](https://rustup.rs/)
2. [Setup tauri](https://tauri.studio/v1/guides/getting-started/prerequisites) (install the npm tauri cli)
2. Build for prod `yarn tauri:build`
