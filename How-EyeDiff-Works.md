EyeDiff is an experimental tool that allows you to identify as many similar screenshots as possible using a database. Originally, I made this tool as an experiment to help our pentesters to automatically find potentially hackable targets from EyeWitness screenshot results.

## Diffing Methods

Image comparison is super difficult, and my methods are nowhere near perfect. You will most likely to have false positives, false negatives, and you may even feel it's super slow.

To be able to compare images, I used these approaches to determine if two screenshots are similar or not:

* MD5 Matching - If the two images match exactly, then obviously it's a match. This is default because it's fast. MD5 matching is also used to filter out known images that never match anything, or known matching images.
* CIE76 Color Difference - CIE76 is a basic formula for comparing color differences between two images. This is the formula: ![CIE76](https://wikimedia.org/api/rest_v1/media/math/render/svg/9452dc1872bffcc360663245e22ca32d5a84f3c1)
* Histogram Difference - This is used to compare the frequency of each unique dominant color.

The following shows a new image takes less than 0.8 seconds to analyze using the last two algorithms (it's less because initially, the tool has to load the cache):

```
$ time ruby id_image.rb -i /tmp/test.png 
[*] Updating cache from references...
[*] Identifying image...
[*] Histogram similarity: 9.827177228058286%
[*] Pixel difference: 0.012708773541618616%
[*] Increasing tomcat popularity by 1
[*] test.png is tomcat!
[*] Popularity Table:
+--------+---+
| tomcat | 1 |
+--------+---+

real	0m0.838s
user	0m0.709s
sys	0m0.116s
```



## Database

EyeDiff uses a directory as a database to store images, or "references", as I call them.

Each target is a sub-directory in this database. And each sub-directory may contain multiple screenshots (or again, "references") to describe how this target might look like.

Each sub-directory might also contain a text file called "notes.txt". This file should contain information or some kind of instructions about how to pentest this target.

## Caching

For performance reasons, caching is used to prioritize and track references.

Things that are tracked include image paths, popularity, and hashes. Sorting is also used, that way most popular matches are arranged first, which means EyeDiff is more likely to find a match more quickly due to the popularity of the target.

While developing this tool, if I ran more than 4000 screenshots against 3 target references, it would take days to complete analyzing everything. Using caching, the tool was able to finish in half a day in the first run. If I ran the same 4000 screenshots again, it only took about 7 minutes. But of course, your experience may vary depending on your hardware.

## XMLRPC

EyeDiff uses XMLRPC for team collaboration. It's pretty simple, there is a server, and each team member may use the client to ask the server to identify their own images.

There is also a reporting feature for the XMLRPC client. You can find it in bin/view_report, which will spawn a web server and a browser, and you will see your matches and notes from there.