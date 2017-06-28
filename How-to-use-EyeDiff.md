The most important pieces of EyeDiff is the server and the client, which communicate in XMLRPC.

To start using EyeDiff, first off you should build up the references directory. This is explained in this [page](https://github.com/wchen-r7/EyeDiff/wiki/How-to-build-the-EyeDiff-database-locally)

After building your directory, ```cd``` to the bin directory, and start the server:

```
ruby server.rb
```

After that, you can use the client tool to search for matches from a directory of images (PNG):

```
ruby client.rb -h [Server IP] -d [directory path to images]
```

While the client is asking the server for matches, you can start the view_report tool to monitor new results:

```
$ ./view_report.sh
```

The view_report tool will spawn a web server at http://localhost:8181. Go to it, and that's where the report is.
