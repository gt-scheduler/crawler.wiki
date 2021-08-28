## How to use this guide

This page includes many jq queries that are intended to be run on the log output of the crawler when it is configured to output newline-delimited JSON (automatically when `CI=true` or when `setLogFormat("json")` is manually called in code).

The following command is the base command for parsing the logs when running locally and using the `yarn start-logged` utility script:

```sh
cat $(find . -type f -name "*.log" | sort -n | tail -1) | jq -cs '.'
```

When trying queries in this page, simply replace the *identity query* (the `.` in the above snippet) with the contents of the snippet (make sure to include single quotes around it).

### Running queries on logs from GitHub Action runs

TODO add this section

## Finding potential issues

The following query gives only log events with level "warn" or "error", which can be useful for finding potential issues:

```py
map(select(.level == "warn" or .level == "error"))
```

## Finding unknown locations

The following query can be used to get all locations that the crawler was unable to match to one of its [known locations](https://github.com/gt-scheduler/crawler/blob/master/src/steps/parse.ts):

```py
map(select(.message == "encountered unknown class locations")) | [.[].missingLocations] | flatten
```