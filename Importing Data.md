## Contents
1. <a href="#overview">Overview</a>
1. <a href="#internal">In-App Uploads</a>
1. <a href="#external">External Uploads</a>

**Please note that this document is a work in progress, with large sections of content missing.**

<a name="overview" />

## Overview

*You will need a running and accessible Pretzel instance in order to run through the following examples.*

<a name="internal" />

## In-App Uploads

TODO

<a name="external" />

## External Uploads

Maps can also be added to Pretzel via external means, such as the command line tool, `curl`. A recommended method to upload maps outside of the app is by using [Postman](https://www.getpostman.com/).

### Using curl

These maps can be uploaded using `curl`:

```
curl -X POST \
     -H "Accept: application/json" \
     -H "Content-type: application/json" \
     -H "Authorization: YOUR_TOKEN" \
     -d @example_map1.json \
     localhost:5000/api/geneticmaps/upload

curl -X POST \
     -H "Accept: application/json" \
     -H "Content-type: application/json" \
     -H "Authorization: YOUR_TOKEN" \
     -d @example_map2.json \
     localhost:5000/api/geneticmaps/upload

```

You should now be able to load `localhost:5000` in a browser and select the two maps for alignment.

### Using Postman

TODO