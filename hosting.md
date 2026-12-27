# Hosting

> [!NOTE]
> This page lists production-ready hosting options for WordPress installations tested with Tainacan. Community users are encouraged to report their experiences here.

To use Tainacan you need a WordPress installation that is _online_. If you have _Information Technology_ skills, you can install it on your own computer, as [described in this section](/xampp). Ideally, though, your site will be hosted on a server, a machine that is always on and permanently connected to the internet. There are many **online hosting** services available, many of them optimized for WordPress.

On this page we list:

- [Features to expect from a hosting service suitable for Tainacan](#what-to-expect-from-a-hosting-for-tainacan);
- [Services known and tested by the community](#third-party-hosting-services-tested);

## What to expect from a hosting for Tainacan?

### WordPress installed

Most essentially, your installation must include [WordPress](https://wordpress.org/ ":ignore"), or at least allow you to install it, with full access to the admin panel. Although Tainacan works with any WordPress version from 4.8 on, we recommend installations with the [most recent version](https://wordpress.org/download/releases/ ":ignore"), above 5.0, to take advantage of every feature, such as the [Gutenberg blocks](/gutenberg-blocks.md). You will need permission to install plugins to activate Tainacan (which, [as mentioned here](/faq.md#what-is-the-difference-between-wpcom-and-wporg), rules out some free plans such as those of [WordPress.com](https://wordpress.com/ ":ignore"));

#### Some server requirements

If your hosting plan includes an installed WordPress, these requirements are most likely already met, but if you are going to install one yourself, make sure you have:

- `Apache` or `Nginx` running;
- `PHP` version 5.6 or higher;
- Expected `PHP` modules:
  - `curl`
  - `exif`
  - `imagick`
  - `gd`
  - `zlib`

Once the Tainacan plugin is activated, you can check on the ["System check" page](/optimization#system-check) whether these requirements are met. If not, you can contact your hosting provider to ask for help with your setup.

### SSL enabled

### Registered domain

In short, registering a domain means having a reserved address on the internet, to which browsers will point when people look up your URL, or link (for example, `myonlinecollection.org`). This is a service separate from hosting the content itself, and it can be done by specific providers (such as [registro.br](https://registro.br/ ":ignore") and [godaddy.com](https://www.godaddy.com/ ":ignore")) or offered by the hosting provider.

## Third-party hosting services tested

Below are links to some hosting services known to members of our community. Note that there may be many others, and we do not necessarily endorse one option over another.

| Service   | Link                                              | Comments                                                                                                       |
| --------- | ------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Hostinger | https://www.hostinger.com.br/hospedagem-wordpress | Simple setup. Includes all the required PHP modules and SSL, and offers a free domain for a while. |
| Hostgator | https://www.hostgator.com.br/                     | Simple setup, with a tool to install WordPress. Includes all the required PHP modules (some older hosting plans lacked the imagick module). Good documentation and support for possible settings. |
