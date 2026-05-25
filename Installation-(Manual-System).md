A manual install works well for users with extremely limited systems and is the recommended method of installation. Docker/Podman is supported, but it has some overhead. I've found the native version to be more efficient.

## Installation of Dependencies

You will need the following tools installed:

- [Git](https://git-scm.com/downloads)
- [Frankenphp](https://frankenphp.dev/docs/#getting-started)
- [NodeJS 22+](https://nodejs.org/en)
- - [PNPM](https://pnpm.io/installation) (optional, preferred over NPM). PNPM or NPM must be installed. 
- [Go 1.24+](https://go.dev/)
- [Valkey](https://valkey.io/topics/installation/) 8+ (or Redis) 

> You may be able to run osse with older versions of the above software. However, the above configuration has been tested and proven to work.

### Installing Media Codecs (FLAC/Orbis)

These tools are optional, but recommended for full functionality.
- orbis-tools 
- flac

These are available on most Linux distros in the default package manager. See below examples. If your package manage isn't listed, you can search for it yourself.

```
sudo apt install vorbis-tools
sudo brew install vorbis-tools

sudo apt install flac
sudo brew install flac
```

### Osse Installation

Clone this repository. It includes the API (osse-core), the web frontend (osse-web), and the broadcast/media server (osse-broadcast).

```
git clone https://github.com/amytho/osse
```

Copy the `.env.example` to a new file called `.env`

You can optionally adjust the domain name and port of the application. The .env file contains instructions if you want to make changes.

> If you use a localhost domain (such as the default osse.localhost), you will need to modify the DNS settings of your clients that are not on the same machine. This is because a localhost domain only supports local (same machine) access. You can simply modify the hosts file on each client to point osse.localhost to the IP of your server. This is accomplished by adding `192.168.1.2 osse.localhost` to `/etc/hosts`, replacing `192.168.1.2` with your local IP address.

The domain name can easily be changed later, so for setup we recommend that you use the default.

Finally, run the script. Developers should use the below settings.
```
chmod +x osse.sh
./osse.sh build
./osse.sh dev
```

Regular users can use the below settings, but it is not (yet) guaranteed to work
```
chmod +x osse.sh
./osse.sh build
./osse.sh run
```

The default username is `osse` and the password is `cassidor`.

### Adding Music

You need to tell Osse where your music library is. You can provide a comma separated list of directories in the .env file for the `OSSE_DIRECTORIES` entry. See below example.

`OSSE_DIRECTORIES="/mnt/laptop-music/my-folder,/mnt/laptop-music/my-other-folder,/home/myuser/Music"`

**You must provide an absolute path for each directory**. Osse will scan subdirectories recursively. If you store your music in a top level music folder, simply point Osse to it and it will scan all of the files.

Click on the settings page on the web frontend. Press the scan button. This will scan your files. When the scan is complete a message will appear verifying that you can leave the page. Your files should be accessible now, happy listening!

### Developers Only

Run this in the osse server project. This will generate intellisense files for your IDE.
```sh
@php artisan ide-helper:generate
@php artisan ide-helper:meta
```

You can also access the php-cli for artisan commands

```
./osse.sh php-cli
./osse.sh php-cli artisan migrate
```