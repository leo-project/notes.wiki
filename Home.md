# LeoFS' Notes

## Management of Benchmark Task
### Filing a benchmark task on [Notes/Issues](https://github.com/leo-project/notes/issues)
* Able to comment your opinion on the issue page
* Able to link the benchmark report and LeoFS’ issues on it
    * ex) [[1.3][benchmark] Checking the impact on performance when a node is killed](https://github.com/leo-project/notes/issues/19)

### Doing the benchmark
* Sharing the first report
* Filing issues of the benchmark on LeoFS’ issues https://github.com/leo-project/leofs/issues, which is written down on the report and linked on the `notes/issue`. The most important things is finding issues, we need to include the detail on the report as below: 

```markdown
### Summary
- Description

### Finding issues
- Subject
   - What happened and How to reproduce if possible
   - Information
       - `leofs-doctor` result (option)
       - Summary of errors
           - Description
           - Error log files
       - [Status:[open|close]] [A link of LeoFS' issue]

### Next Action
- Subject
    - Description
```

* Writing down the next action

### Fixing the issues
* We need to solve [the issues which is related to the benchmark](https://github.com/leo-project/leofs/issues)
* After fixing all of the issues, benchmarking it and sharing the result
