**Objective:** improve [REST Fest Video Project](http://videos.restfest.org/) discovery, sharing, and curation.

**Stuff:**

 - [Very basic Python-based Web Annotation Protocol server](https://github.com/bigbluehat/web-annotation-protocol-server)
 - [Popcorn.js](http://popcornjs.org/) video annotator/player/thing
 - [Vimeo Player API](https://github.com/vimeo/player.js)
 - [Web Annotation Data Model](https://www.w3.org/TR/annotation-model/)

Contribute metadata by leaving a Vimeo comment with the following format:

```
title: [title]
speaker: [speaker's name]
year: [year]
keywords: [optional comma-separated keywords]
```


Repo for exporting vimeo videos:

https://github.com/hamnis/restfest-vimeo-export

Repo for video metadata (manually) extracted from wiki pages:

https://github.com/arno-di-loreto/restfest-videos-data

Repo for merging vimeo data and wiki data (generated json file in ./target):

https://github.com/arno-di-loreto/restfest-videos-data-postprocessor

The Files named IDENTIFIER_meta.xml  IDENTIFIER needs to be a unique name i.e. RESTFest20XX_1_meta.xml
<metadata>
  <collection>opensource_movies</collection>
  <mediatype>movies</mediatype>
  <title>My Home Movie</title>
  <runtime>2:30</runtime>
  <director>Joe Producer</director>
</metadata> 


Temporary Demo Page: http://cbb9876c.ngrok.io/

Code for demo page: https://gist.github.com/aslagle/007a411a21bf8fe71f5966fc1cc9332c