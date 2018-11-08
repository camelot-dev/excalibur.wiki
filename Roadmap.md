This page of the wiki details the development roadmap for Excalibur. You can check out the [HISTORY.md](https://github.com/camelot-dev/excalibur/blob/master/HISTORY.md) to see release history.

We're participating in [Pioneer](https://pioneer.app/)! Here is a list of features we plan to ship:

- ~MySQL and Celery support~
- Web interface enhancements
    - **Workspace**
        - ~More Camelot options~
        - ~Table auto-detection (Load table areas on image)~
        - Save rule as preset
        - **Select existing rule** (Load table areas/columns on image)
        - Start job with a rule and one/multiple uploaded PDFs
    - **Rules**
        - View rule parameters
        - Modify existing rules
        - Upload and download rules as JSON to move them between Excalibur installations
    - **Jobs**
        - **Start job with a rule and one/multiple uploaded PDFs** (A list/directory-like view where user can multi-select uploaded PDFs)
        - View existing jobs and download data

### Week 1

**Progress update due November 5, 12pm IST**

- ~Add static website (tryexcalibur.com)~
- ~Add MySQL and Celery support~
- ~Table auto-detection~
    - ~Add option to return table boundaries (Camelot [#186](https://github.com/socialcopsdev/camelot/issues/186))~
    - ~Add auto-detection to workspace~
        - **Q: How to guess between lattice/stream?**<br>**A: Compute both and load different detections based on selected flavor.**

### Week 2

**Progress update due November 12, 12pm IST**

- Add stream auto-detection (Camelot [#102](https://github.com/socialcopsdev/camelot/issues/102))
- Workspace
    - Save rule as preset
    - Select existing rule (Load table areas/columns on image)
- Rules
    - View rule parameters
    - Modify existing rules
    - Upload and download rules as JSON to move them between Excalibur installations

### Week 3

**Progress update due November 19, 12pm IST**

-

### Week 4

**Progress update due November 26, 12pm IST**

-

<hr>

**Note: Expect each milestone to be more detailed and linked with issues soon!**

## v0.2.0 ✔️ 

- Configurable with MySQL and Celery for parallel and distributed workloads. (By default, sqlite and multiprocessing are used for sequential workloads.)

## v0.3.0

- Table extraction rules as saved presets which can then be applied on different PDFs to extract tables with similar structures.

## v0.4.0

- Extract tables from multiple PDFs in one go using an extraction rule by starting jobs.

## v0.5.0

- Incoming/outgoing webhooks.
