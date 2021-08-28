## How to use this guide

This page includes many jq queries that are intended to be run on the log output of the crawler when it is configured to output newline-delimited JSON (automatically when `CI=true` or when `setLogFormat("json")` is manually called in code).

The following command is the base command for parsing the logs when running locally and using the `yarn start-logged` utility script:

```sh
cat $(find . -type f -name "*.log" | sort -n | tail -1) | jq -cs '.'
```

When trying queries in this page, simply replace the *identity query* (the `.` in the above snippet) with the contents of the snippet (and make sure to include single quotes around it).

### Running queries on logs from GitHub Actions runs

To get logs from GitHub Actions runs in the form where you can query them, follow these steps:

1. Next to the log search bar, click the Gear icon and click "View raw logs"
2. Save the file that opens up to your computer, and copy the path it is at
3. In a terminal, run the following command, replacing `downloaded_log.txt` with the path of the downloaded file (**note**: this command will probably only work on Unix-like systems (Linux and probably macOS), so your mileage may vary. If you're running into issues, try running it on a Linux computer):

    ```sh
    cat downloaded_log.txt | grep '"ts":"' | sed -re 's/^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}.[0-9]+Z //' | jq -cs '.'
    ```
    In this command just as the previous one, simply replace the *identity query* (the `.` in the above snippet) with the contents of snippets from later on in this page (and make sure to include single quotes around it).

## Finding potential issues

The following query gives only log events with level "warn" or "error", which can be useful for finding potential issues:

```py
map(select(.level == "warn" or .level == "error"))
```

## Finding unknown locations

The following query can be used to get all locations that the crawler was unable to match to one of its [known locations](https://github.com/gt-scheduler/crawler/blob/master/src/steps/parse.ts):

```py
map(select(.message == "encountered unknown class locations")) | [.[].missingLocations] | flatten | unique
```