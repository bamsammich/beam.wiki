# Filtering and Delete

beam supports glob-based include/exclude filtering, size filters, and destination cleanup — designed to be compatible with rsync conventions.

## Exclude and Include

Use `--exclude` and `--include` to filter files by glob pattern. These flags are repeatable and processed in CLI order (left to right), with the first matching rule winning.

```bash
# Exclude all .log files
beam -a --exclude "*.log" /src /dst

# Exclude a directory
beam -a --exclude "node_modules/" /project /backup/project

# Exclude logs but include one specific log
beam -a --exclude "*.log" --include "important.log" /src /dst

# Multiple excludes
beam -a --exclude "*.tmp" --exclude "*.cache" --exclude ".git/" /src /dst
```

### Pattern Syntax

Patterns use glob matching:

| Pattern | Matches |
|---------|---------|
| `*.log` | Any file ending in `.log` at any depth |
| `node_modules/` | Directories named `node_modules` |
| `*.{tmp,cache}` | Files ending in `.tmp` or `.cache` |
| `debug_*` | Files starting with `debug_` |

### Rule Priority

Rules are evaluated in the order specified on the command line. The first matching rule determines whether a file is included or excluded. Files that don't match any rule are included by default.

```bash
# Order matters: this excludes all .log except important.log
beam --include "important.log" --exclude "*.log" /src /dst

# This excludes ALL .log files (exclude is checked first)
beam --exclude "*.log" --include "important.log" /src /dst
```

## Filter Files

For complex rule sets, put rules in a file and use `--filter`:

```bash
beam -a --filter rules.txt /src /dst
```

Filter file syntax (one rule per line):

```
# Comments start with #
- *.log
- *.tmp
- .git/
+ important.log
- node_modules/
```

Lines starting with `-` are exclude rules. Lines starting with `+` are include rules. Empty lines and lines starting with `#` are ignored.

## Size Filters

Filter files by size using `--min-size` and `--max-size`:

```bash
# Only copy files larger than 1 MB
beam -a --min-size 1M /src /dst

# Only copy files smaller than 100 MB
beam -a --max-size 100M /src /dst

# Copy files between 1 MB and 1 GB
beam -a --min-size 1M --max-size 1G /src /dst
```

Size suffixes: `K` (kilobytes), `M` (megabytes), `G` (gigabytes).

## Delete

The `--delete` flag removes files from the destination that don't exist in the source. This makes the destination an exact mirror of the source.

```bash
# Mirror source to destination, removing extra files
beam -a --delete /src /dst
```

`--delete` runs as a separate pass after copying completes. It respects filter rules — excluded files on the destination are not deleted.

### Dry Run with Delete

Use `--dry-run` to preview what would be deleted:

```bash
beam -a --delete --dry-run -v /src /dst
```

This shows which files would be copied and which would be deleted, without making any changes.

## Combining Filters

Filters compose naturally:

```bash
# Archive mode, exclude temp files, only files over 1KB, mirror destination
beam -a \
  --exclude "*.tmp" \
  --exclude "*.cache" \
  --min-size 1K \
  --delete \
  /project /backup/project
```
