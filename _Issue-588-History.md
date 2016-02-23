History of load test results ([#588 comment](https://github.com/versionpress/versionpress/issues/588#issuecomment-185712454)):

---

Batch implementation seems to be not doable without spending plenty of time. I've implemented merge driver in `bash` and also in `php`. Both implementations have some pros and cons:

**Php implementation**
- Php implementation can be run on both Windows as well as Linux using same implementation.
- dependant on path to php binary path, which is correctly stated only in `PHP_BINARY` available from php 5.4+ (see #726 )

**Bash implementation**
- No need for external binary
- Only on Linux

Before sticking to one or another, I've made some load tests. The load test itself consists of this scenario:

1. prepare X files, commit them to `master`
2. switch to `branch`, update files and commit them
3. switch back to `master`, update files and commit them
4. merge `branch` into `master`

Firstly I've run this scenario without custom merge driver on 100 and 1000 files. On Windows only `php` implementation was run.

**Linux**

 Merge without custom driver on Linux | 0.29 Sec |
 --- | ---

Following table shows results comparing both custom merge driver implementations.

100 files on Linux | Php driver | Bash driver |
--- | --- | ---
Driver full implemenation | 3.2 Sec | 2.4 Sec |

1000 files on Linux | Php driver | Bash driver |
--- | --- | ---
Driver full implemenation | 26.5 Sec | 18.65 Sec |
Driver dummy implemenation * | 25.3 Sec | 7.1 Sec |

\* dummy implementation only passes original merge command to underlying `git merge-file` without any custom logic.

**Windows**

Merge without custom driver on Windows | ? Sec |
 --- | ---

100 files on Windows | Php driver | Bash driver |
--- | --- | ---
Driver full implemenation | 12.1 Sec | x |

1000 files on Windows | Php driver | Bash driver |
--- | --- | ---
Driver full implemenation | 109.4 Sec | x |
Driver dummy implemenation | ? Sec | x |

From the results I assume that merging using custom merge driver has linear time complexity. `php` implementation seems to be remarkably slower only on Windows environment, so I think we can use it in VersionPress.

TODO : get missing numbers from @borekb :)