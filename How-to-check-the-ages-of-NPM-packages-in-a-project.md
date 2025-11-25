Recently I wanted to check that none of the packages in a project I'd run `npm update` in had been updated on November 21, 2025, or later. Why? The Shai-Hulud 2.0 attack apparently started on that day (or November 24). I did this by getting the last-modified date from the headers of each package download in the project's `package-lock.json` file. 

There is probably a better way to do this, but this was not painful. This could also be scripted easily enough. 

## Getting and examining the last-modified dates

1. Create a directory to work in and copy the project's `package-lock.json` file there. 
2. Grep for "resolved," and to save some time in later steps, uniquify: 

```
% grep resolved package-lock.json > npm_files
% sort -u npm_files > npm_unique
```

3. The lines in the `npm_unique` file will look this: 
```
      "resolved": "https://registry.npmjs.org/yargs-parser/-/yargs-parser-21.1.1.tgz",
```

We want just the URLs. There are lots of ways to do this and I went with just opening the file in a text editor and doing some global search-and-replace to remove `     "resolved": "` and `",`

4. Use `wget` to make HEAD requests for all those files and log the responses: 
```
% wget -S --method=HEAD -i npm_unique -o log
```

5. Grep the "Last-Modified" headers: 
```
% grep Last-Modified log > last-modified
```

Unfortunately, the Last-Modified header format is, e.g., `Wed, 19 Nov 2025 23:36:14 GMT`, which means I can't do a naive sort. I chose to just grep for 'Nov 2025' and then examine the dates that remained. If this were more than a one-off, it would make sense to either do some format-aware date manipulation, or just dump these dates into a spreadsheet. 

## Validation

Verify that you got a successful response and last modified date by comparing the line count of the `npm_unique` file to the number of `HTTP/1.1 200 OK` responses logged and the number of files in the `last-modified` file: 

```
~/tmp/npm-checks % wc -l npm_unique 
759 npm_unique
~/tmp/npm-checks % grep 'HTTP/1.1 200 OK' log | wc -l
759
~/tmp/npm-checks % wc -l last-modified
759 last-modified
```



