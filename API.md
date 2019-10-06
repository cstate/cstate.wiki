**The read-only API is available starting from version 4.**

* Information is delivered in JSON (RFC 4627).
* All links will end in `/index.json`.
* The output may not always be clean (you may see empty lines, commas on the next line for no reason, and so forth). This is because the JSON is generated similarly to a HTML page (but with the right headers and so forth). At the time of writing, there is no obvious fix to this problem.
* The status will basically always respond with 200 - OK.
   * Because cState is static, the only **error code** it can really respond with is 404 - Not Found. If there is an error or mistake in the final JSON, the site will likely just not build, or the value will be `<no value>`, etc.
* This is an experimental feature, but it should work without many glitches.
* Please report bugs, if you catch them!

## Getting basic information and summaries

The homepage URL + `/index.json`

E.g.: https://cstate.mnts.lt/index.json

* Outputs current status
* Outputs many useful config values (title, description, logo link)
* Outputs version of the API
* Outputs version of cState

### Example output

```json
{
  "is": "index",
  "cStateVersion": "4.0",
  "apiVersion": "1.0",
  "title": "Eggsample Status",
  "languageCodeHTML": "en",
  "languageCode": "en",
  "baseURL": "http://localhost:1313/", 
  "description": "We continuously monitor the status of our services and if there are any interruptions, a note will be posted here.",
  "logo": "http://localhost:1313/logo.png",
  "categories": [
    
      {
        "name": "North Coast",
        "description": "The main servers are located here.",
        "hideTitle": false,
        "closedByDefault": true
      }
    ,
      {
        "name": "East Coast",
        "hideTitle": false,
        "closedByDefault": false
      }
    ,
      {
        "name": "Uncategorized",
        "hideTitle": true,
        "closedByDefault": false
      }
    
  ],
  "systems": [
    
      {
        "name": "Gateway",
        "category": "North Coast"
      }
    ,
      {
        "name": "Backup Gateway",
        "category": "East Coast"
      }
    ,
      {
        "name": "API",
        "description": "The guts of the application.",
        "category": "Uncategorized"
      }
    ,
      {
        "name": "Media Proxy",
        "description": "This is the service responsible for serving images, audio, and video. It is reliant on our CDN.",
        "category": "Uncategorized"
      }
    
  ],

  
  "buildDate": "2019-10-06",
  "buildTime": "10:56",
  "buildTimezone": "EEST",
  "summaryStatus":
  
    "disrupted",
  
  "colorBrand": "0a0c0f",
  "colorOk": "008000",
  "colorDisrupted": "cc4400",
  "colorDown": "e60000",
  "colorNotice": "24478f",
  "alwaysKeepBrandColor": "true",

  "googleAnalytics": "UA-00000000-1"
}
```

## Getting an issue

Add `/index.json` to the end of the URL. For example, if you have a permalink like this: `http://localhost:1313/issues/2018-05-25-us-east-conn-issues/` it’ll be `http://localhost:1313/issues/2018-05-25-us-east-conn-issues/index.json`.

You will then be shown the `.Content` and essential frontmatter information.

### Example output

```
{
  "is": "issue",
  "title": "New Pipeline Rollout",
  "createdAt": "2019-10-05 16:24:00 +0000 UTC",
  "permalink": "http://localhost:1313/issues/2019-10-08-testing-new-pipeline/",
  "severity": "disrupted",
  "resolved": "false",
  "informational": "<no value>",
  "resolvedAt": "2019-10-05 16:58:00",
  "affected": ["API"],
  "filename": "2019-10-08-testing-new-pipeline.md",
  "body": "\u003cp\u003eThere may be disruptions in the rollout.\u003c/p\u003e\n"
}
```

## Getting a regular page

Link of the page + `/index.json`

E.g.: https://cstate.mnts.lt/pages/example-page/index.json

### Example output

```
{
  “is”: “issue”,
  “title”: “New Pipeline Rollout”,
  “createdAt”: “2019-10-05 16:24:00 +0000 UTC”,
  “permalink”: “http://localhost:1313/issues/2019-10-08-testing-new-pipeline/”,
  “severity”: “disrupted”,
  “resolved”: “false”,
  “informational”: “<no value>“,
  “resolvedAt”: “2019-10-05 16:58:00",
  “affected”: ["API"],
  “filename”: “2019-10-08-testing-new-pipeline.md”,
  “body”: “\u003cp\u003eThere may be disruptions in the rollout.\u003c/p\u003e\n”
}
```