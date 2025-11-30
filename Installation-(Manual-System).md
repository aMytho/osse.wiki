A manual install is more difficult than a Docker/podman install, but it works well for users with extremely limited systems.

## Installation of Dependencies

The server, web client, and broadcast server must be installed.

You will need the following tools installed:

- [Git](https://git-scm.com/downloads)
- PHP 8.4 with the PCNTL extension `/bin/bash -c "$(curl -fsSL https://php.new/install/linux/8.4)"`
- [NodeJS 22+](https://nodejs.org/en)
- [PNPM](https://pnpm.io/installation) (optional, preferred over NPM). PNPM or NPM must be installed. 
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

Clone this repository, the web client, and the broadcast server.

```
git clone https://github.com/amytho/osse --recurse-submodules
```

Start the server. Copy the `.env.example` to a new file called `.env`

Open this file and uncomment the development variables at the top of the file.

```
cd osse
cp .env.example .env
# Don't forget to uncomment the variables at the top of the .env file!
composer install
composer run dev
```

In another terminal window:
```
cd osse-web
pnpm install
pnpm start
```

In another terminal window:
```
cd osse-broadcast
chmod +x dev-run.sh
./dev-run.sh
```

This will start the server. You can modify any of the .env variables that you need. The pnpm command will include the URL of your web client which you will use to access Osse. By default, the ports are correct without any need for changes.

The default username is `osse` and the password is `cassidor`.

### Configuration

If you want to access the project from another device, adjust the cookie, session, and sanctum fields. We will provide examples before release. Alternatively, make an issue to get support. This is a Laravel .env.

### Adding Music

You need to tell Osse where your music library is. You can provide a comma separated list of directories in the .env file for the `OSSE_DIRECTORIES` entry. See below example.

`OSSE_DIRECTORIES="/mnt/laptop-music/my-folder,/mnt/laptop-music/my-other-folder,/home/myuser/Music"`

**You must provide an absolute path for each directory**. Osse will scan subdirectories recursively. If you store your music in a top level music folder, simply point Osse to it and it will scan all of the files.

Click on the settings page on the web frontend. Press the scan button. This will scan your files. When the scan is complete a message will appear verifying that you can leave the page. Your files should be accessible now, happy listening!

### Alternative Installation

While this method will work, we strongly suggest you use the [Docker method of installation](https://github.com/aMytho/osse/wiki/Installation-(Docker-Podman)) because it is much easier and requires less configuration.

### Developers Only

Run this in the osse server project. This will generate intellisense files for your IDE.
```sh
@php artisan ide-helper:generate
@php artisan ide-helper:meta
```