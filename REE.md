# REE (Roleplay Environment Engine)

REE seeks to be a lightweight library that provides utility for itself and other plugins to extend. It is completely separate and compatible with ESX.

> ### Dependencies
>
> REE requires the following additional plugins:
> * [async](#)
> * [mysql-async](#)
> * [NativeUILua-Reloaded](#)
>
> Make sure that the plugin folder names match exactly!

## Components

* **[REE.Lib](REE.Lib)** - Callable library functions
* **[REE.Data](REE.Data)** - Data including blips, emotes, weapons, and more

## REE Core Plugins

All features have been abstracted and removed from the `ree-core` plugin as much as possible, and moved into the following independent plugins:

* [ree-core](#) - The REE library core library (required)
* [ree-emotes](#) - Provides the ability for players to play any emote
* [ree-money](#) - Provides player banking and ATM capabilities
* [ree-phone](#) - Provides access to the phone and direct player calling
* [ree-queue](#) - Provides a connection queue with advanced priority ranking
* [ree-voice](#) - Provides player control of voice range