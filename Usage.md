cState is a powerful status page software. Here is how you can use it.

*This documentation has last been updated for `v2-rc1`.*

## Install & upgrade

The [README](https://github.com/mistermantas/cstate/blob/master/README.md) has information on how to set up and upgrade your instance of cState.

For this tutorial, it assumed that you have set up your site like this:

```
content/
  issues/
    test-issue.md
  stats.html
layouts/
static/
  logo.png
themes/
  cstate/
    ...
config.yml
```

The cState core is housed under the `cstate/` directory and synced with this repository.

cState is tested with Hugo 0.41 as the minimum version. It may not function in earlier releases.

## Creating incidents (method 1)

Incidents are simply Markdown files (like `test-issue.md`) that are under `content/issues/`. They are formatted in such a way that cState can recognize the inputted data and generate your status page appropriately.

So, if you want to add a new issue, you will create a file such as `major-us-east-outage.md` then set it up with the right data, like this:

```md
—
Title: Major outage in East US
Date: 2017-02-30 14:30:00
Resolved: true
ResolvedWhen: 2017-02-30 16:00:00
Severity: down
Affected:
  - API
Section: post
—

*Monitoring* - After hitting the ole reboot button Example Chat App is now recovering. We’re going to continue to monitor as everyone reconnects. {{< track "2018-04-13 16:50:00" >}}

*Investigating* - We’re aware of users experiencing unavailable guilds and issues when attempting to connect. We’re currently investigating. {{< track "2018-04-13 15:54:00" >}}
```

Time to break that down.

`Title`: This is the one of the most important parts of an incident. *(required)*  
`Date`: An ISO-8601 formatted date. Does not include time zone. This is when you first discovered the issue. *(required)*  
`Resolved`: Whether issue should affect overall status. Either `true` or `false`. *(boolean, required)*  
`ResolvedWhen`: An ISO-8601 formatted date. Does not include time zone. This is when downtime stopped. You may set the time that downtime ended without completely resolving the issue (thus leaving time for monitoring).  
`Severity`: If an issue is not resolved, it will have an applied severity. There are 3 levels of severity: `notice`, `disrupted`, and `down`. If there are multiple issues, the status page will take the appearance of the more drastic issue (such as `disrupted` instead of `notice`). *(required)*  
`Affected`. Add the items that were present in the config file which should alter the status of each individual system (component). *(array, required)*  
`Section`. This must be `issue`, so that Hugo treats it as one. *(required)*  

You may have also noticed that all this data is encapsulated within the bounds of three dashes `---`. Underneath that is some space for Markdown-formatted text. This is where you can detail the issue at hand and update your users on the status of the issue.

Apart from obvious Markdown formating (like `*italic*, **bold**), you can also embed dates using this shortcode: `{{< track "2018-04-13 15:54:00" >}}`. That is an ISO 8601 date. Keep in mind that you must define seconds.

## Creating incidents (method 2)

All that may seem daunting, as it requires you to push the changed Git repository to GitHub, GitLab, or whatever else you are using. God forbid it's not BitBucket.

With tools like prose.io & Netlify CMS, creating issues can be less of a pain.

### prose.io

Setting up prose.io with your cState repo takes almost no effort, as it's seamlessly intergrated with your Git experience. Just make sure that you define the right metadata.

### Netlify CMS

TBD

## Setting up monitoring

cState does not have monitoring built-in at this point in time. It is supposed to be a hub for getting up to date information about downtime and analyzing it. You may use a free service such as [Uptime Robot](https://uptimerobot.com) to track uptime and link to their monitoring tools with [custom tabs](https://github.com/mistermantas/cstate/wiki/Customization#tabs).

If you use another monitoring tool that has a small embed, you can also use [custom HTML partials on the systems](https://github.com/mistermantas/cstate/wiki/Customization#systems) to add monitoring right under the title of the component.