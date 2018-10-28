This page of the wiki details the development roadmap for Excalibur. You can check out the [HISTORY.md](https://github.com/camelot-dev/excalibur/blob/master/HISTORY.md) on the repo to see release history.

We're participating in [Pioneer](https://pioneer.app/)! Here is a list of features we plan to ship:

- **Workspace**
    - More library options
    - Table auto-detection
    - Save new rule
    - Select existing rule
    - Start job with a rule and one/multiple uploaded PDFs
- **Rules**
    - View rule parameters
    - Modify existing rules
    - Upload and download rules as JSON to move them between Excalibur installations
- **Jobs**
    - Start job with a rule and one/multiple uploaded PDFs
    - View existing jobs and download data

### Week 1

### Week 2

### Week 3

### Week 4

<hr>

**Note: Expect each milestone to be more detailed and linked with issues soon!**

## v0.2.0
- Table extraction rules as saved presets which can then be applied on different PDFs to extract tables with similar structures.
- Extract tables from multiple PDFs in one go using an extraction rule, by starting jobs.
- Make it configurable with MySQL and Celery for parallel and distributed workloads. (By default, sqlite and multiprocessing are used for sequential workloads.)

## v0.3.0

- Job scheduling and incoming/outgoing webhooks.
