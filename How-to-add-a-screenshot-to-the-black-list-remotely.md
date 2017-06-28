EyeDiff is not perfect, and sometimes you will run into false positives. If you see one, you can report it to the EyeDiff server, so that it gets added to the black list.

To do so, you should be able to see that on your report page (run view_report.sh), each image comes with an MD5 hash. Copy this hash, and run the client tool like this:

```
ruby client.rb -h 127.0.0.1 -e [MD5]
```

Once the MD5 is on the server, you will never get it again unless you add a new reference to the server.

Adding a new reference to the server will empty the black list.