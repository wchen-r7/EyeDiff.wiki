EyeDiff is a tool that allows you to identify as many similar images as possible using a database. Originally, I made this tool as an experiment to help our pentesters to automatically find potentially hackable targets from EyeWitness screenshot results.

## Diffing Methods

EyeDiff currently uses these two ways to identify a target:

1. MD5 matching - If the two images match exactly, then obviously it's a match. This is default because it's fast.
2. Pixel matching - If the two images look kind of similar, then the tool may consider them a match. For example, say you have two screenshots for google.com: the challenge is that Google sometimes changes their logo, in that case the images won't match by MD5, but pixel matching may be able to. Note, pixel matching is much slower.

## Database

EyeDiff uses a directory as a database to store images, or "references", as I call them.

Each target is a sub-directory in this database. And each sub-directory may contain multiple screenshots (or again, "references") to describe how this target might look like.

Each sub-directory might also contain a text file called "notes.txt". This file should contain information or some kind of instructions about how to pentest this target.

## Caching

Because pixel matching is a slow process and takes up a lot of space due to initialization (a process to turn an image into a ChunkyPNG object), caching was used to make up for this performance loss. The EyeDiff cache will store all the references in memory, and have the first 20 initialized by default.

Sorting is also used for the EyeDiff cache. The most popular matches are arranged first, that way EyeDiff is more likely to find a match more quickly due to the popularity of the target.

## XMLRPC

EyeDiff uses XMLRPC for team collaboration. It's pretty simple, there is a server, and each team member may use the client to ask the server to identify their own images.

There is also a reporting feature for the XMLRPC client. You can find it in bin/view_report, which will spawn a web server and a browser, and you will see your matches and notes from there.