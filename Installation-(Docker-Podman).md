Docker installation is heavier than a native installation, but allows for a fully isolated installation. You can also use Podman as a drop in replacement for Docker, provided you add the docker.io registry.

## Installing Docker/Podman

You need to install either Docker or Podman, but not both. These are both tools that run virtualization software. This will keep Osse contained and allow you to easily start and stop the server without installing a bunch of dependencies on your system.

[Install Docker](https://docs.docker.com/desktop/) - Install Docker with the Desktop GUI.

[Install Podman](https://podman.io/) - Install Podman with the Desktop GUI.

You also need to install either Docker Compose or Podman Compose. These are usually a separate package. For example, to install Podman Compose on Linux:

```
sudo apt install podman-compose
```

If you installed the desktop client of Podman, you can install it from within the app. 

Once one of these tools (Docker or Podman) has been installed, restart your system.

### Adding the Docker Registry (Podman Only)

Add this line in your /etc/containers/registries.conf file (or platform equivalent): 

`unqualified-search-registries = ["docker.io"]`. Make sure it isn't commented out with a #

## Osse Setup

Start by cloning the projects. This will install the Laravel API, Angular Frontend, and Go SSE Server.

```
git clone https://github.com/amytho/osse
```

Next, copy the `.env.example` file to `.env` (.env will be a new file that is a copy of .env.example).

```
cp .env.example .env
```

## Osse Env

Most users will need to customize the .env file. Open it with your favorite text editor.

### Adding Music

Add the location of your music folder to the OSSE_DIRECTORIES variable. You should choose the top-most folder. If you have multiple directories on different devices (or located on different drives), you may want to use symlinks.

> Symlinks are untested, but should work. If you have a problem please open an issue.

### URLs and Ports

You can customize the URL and port Osse runs on. Osse must use HTTPS.

OSSE_DOMAIN is the base URL you use to access Osse. If you will only access the server from the device you are running Osse with, `osse.localhost` is a great option. If you want to use it on other devices in your network, use the local/private IP of the device Osse is running on. If you have a custom domain name available (or you want one via /etc/hosts manipulation), you can enter that as well.

Ports can be any number you wish, provided they do not interfere with any running systems or each other. The default ports are a great option. While you can use port 80 or 443, you must give Docker/Podman access to run on privileged ports. This will require some research for your system. **You need to uncomment OSSE_DOCKER_PORT** variable. This is the port you will access osse with outside of the container. You should not add the port to the OSSE_DOMAIN variable for docker installs.

### Final Setup

```sh
chmod +x osse.sh
./osse.sh build_env
```

If you make any changes to the .env, please run ./osse.sh build_env (or ./osse.sh build for full rebuild) and rebuild the docker container with `docker compose up --build`

## Run Osse

Next, run the project with Docker or Podman.

```
docker compose up --build
podman compose up --build
```

Open the web frontend and login. https://osse.localhost:8443

> Note that your URL may be different if you changed the protocol, host, or port.

The default username is `osse` and the default password is `cassidor`.
