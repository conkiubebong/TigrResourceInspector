# tigr_resource_inspector

Tigr Resource Inspector: standalone CLI application that diagnoses memory/resource leaks in Tigr programs (UMDH-like), by comparing before/after allocation-record snapshots exported from a Tigr debug-profile build and ranking leaks by call-site. Built on the tigr_memprofile library.

## Install

```sh
daomai install tigr_resource_inspector
```

## Import

```python
import resource_inspector
```
