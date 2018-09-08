Starting with v3.0, cState supports internalization.

## Available translations

You can view all the available translations by going into the `data/lang` folder. The file names for each (like `en` or `lt`) show what code you’ll need to use.

> ⚠ If you add a code that doesn’t exist, cState will just not show any text. So don’t do that.

## Add your translations

cState is easy to translate.

1. Fork the repo.
2. Create a new file in `data/lang` and name it after the ISO 639-1 abbreviation (see: [1](https://www.w3schools.com/tags/ref_language_codes.asp) or [2](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes)). The file extension should be `.yml`.
3. Copy the contents of the `en.yml` file. The English file is the base.
4. Now all you need to do is translate all the strings! You can leave strings empty (just enter a `#` in place of a translation) or leave a `#` with some notes. It’s just YAML.
5. Edit the `/static/admin/config.yml` file and add your language to the `name: 'languageCode'` field. If you can’t do this — ask for this change once you make a pull request.
6. Now you’re ready to make a pull request [here](https://github.com/cstate/cstate/pulls?q=is%3Apr+is%3Aopen+sort%3Aupdated-desc).

It’s recommended that you provide a way to verify the translations as well. *Make sure all strings are translated* or else cState will not show any strings.