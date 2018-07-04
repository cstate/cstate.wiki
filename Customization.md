cState can be customized in a number of different ways.

*This documentation has last been updated for `v2-dev1`.*

## Basic

### Changing site name

The title of your site will show up in `meta` tags, the browser’s title bar, and at the bottom of the footer. It is recommended to add “Status” at the end of your site’s title, so that search engines know this isn’t your main site.

In your website `config.yml` file, change the `title` string.

```yml
# What is your status page called?
# Shows up in the browser bar and meta tags
title: Discord Status
```

### Changing site language

At this point in time, only English is supported. However, you may change language that is used in the `html[lang]` attribute that bots use to see what language your page uses.

In your website `config.yml` file, change the `languageCode` string.

```yml
# What language is this page in?
# Only alters the html[lang] attribute
languageCode: en-US
```

## For developers

### Custom CSS

If you want to add any custom styling, you may link to one file with all your modifications with one advanced setting in the configuration file. This has *intentionally* been left uncommented, as it is not an advanced feature for developers.

*Please note that, due to this styling being in a seperate file, on a spotty connection, custom CSS may not load. This is unlikely to happen, but should be noted.*

In your website `config.yml` file, uncomment the `customCSS` string and set it to point to your custom CSS.

```yml
# Custom JavaScript file
customJS: /custom.js
```

### Custom JS

If you want to add any custom scripting, you may link to one file with all your modifications with one advanced setting in the configuration file. This has *intentionally* been left uncommented, as it is not an advanced feature for developers.

In your website `config.yml` file, uncomment the `customJS` string and set it to point to your custom script.

```yml
# Custom JavaScript file
customJS: /custom.js
```

### Custom HTML

Custom HTML support is coming soon.