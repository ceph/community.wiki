## List
| Action | Category | Status | Requester | Reviewer | Date | SHA-1 pin | Comments |
|--------|----------|:------:|-----------|----------|------|-----------|----------|
| [`actions/*`](https://github.com/actions) | Official | ✅ | * | [@epuertat](https://github.com/epuertat)  | 2025-03-19 |
| [`ceph/*`](https://github.com/orgs/ceph/repositories?type=source&q=action) | Ceph | ✅ | * | [@epuertat](https://github.com/epuertat)  | 2025-03-19 | | [`ceph/ceph-pr-checklist-action`](https://github.com/ceph/ceph-pr-checklist-action) |
| [`docker/*`](https://github.com/docker)   | Verified | 🚧  | [ceph-nvmeof](https://github.com/ceph/ceph-nvmeof) | [@epuertat](https://github.com/epuertat)  | 2025-03-19 |
| [`andstor/file-existence-action`](https://github.com/marketplace/actions/file-existence) | 3rd party | 🚧 | [ceph-nvmeof](https://github.com/ceph/ceph-nvmeof) | [@epuertat](https://github.com/epuertat)  | 2025-03-19 | [`andstor/file-existence-action@076e0072799f4942c8bc574a82233e1e4d13e9d6`](https://github.com/andstor/file-existence-action/releases/tag/v3.0.0) (v3.0.0) | [`main.ts`](https://github.com/andstor/file-existence-action/blob/076e0072799f4942c8bc574a82233e1e4d13e9d6/src/main.ts)✅  | 

## Review process
The following is a list to identify red flags/smells in order to approve or help select among different Actions providing similar functionality:
- [ ] Contributors: ideally >1.
- [ ] Stars: ideally > 10.
- [ ] Dependants (e.g: `https://github.com/<action_owner>/<action_repo>/network/dependents`): ideally >1000.
- [ ] Code Review: no obfuscated code (base64)
- [ ] Code Review: no handling of Github Token or other secrets (printing to logs, writing to disk, HTTP requests).
- [ ] Code Review: no dependencies (besides Github SDK/API) or dependendencies have been screened as well.