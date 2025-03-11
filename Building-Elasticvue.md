If you want to build elasticvue you have to setup the repository:

```bash
git clone https://github.com/cars10/elasticvue.git
cd elasticvue
```

Then you can build your preferred version of elasticvue.

## Browser extensions

To build the browser extensions for chrome, edge and firefox you have to run:

```bash
make build_browser_extensions
```

This will create zip files in `./artifacts`, for example `elasticvue-1.0.0-chrome.zip`.


## Docker image

You can directly use the included `Dockerfile` to build the docker image:

```bash
make build_docker_nginx
make run_docker_nginx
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
make build_docker_nginx_multiarch
```

## Web version (for self hosting)

You can check the `Dockerfile` to see how you can host elasticvue. But to build the `dist` folder simply run:

```bash
yarn install
yarn build
```

## Desktop app

### Docker
You can use this command to build the tauri desktop app for linux inside a docker image:

```bash
make build_docker_tauri
```

Find the build artifacts in `src-tauri/target/release/bundle`

### Native
Elasticvue uses [tauri](https://tauri.studio/) to create the desktop application.

1. [Install rust](https://rustup.rs/)
2. [Setup tauri](https://tauri.app/start/prerequisites/) (install the npm tauri cli)
3. Build for prod `make build_tauri`

Find the build artifacts in `src-tauri/target/release/bundle`


