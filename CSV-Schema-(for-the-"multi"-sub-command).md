In order to use the `multi` sub-command, add a row for each collection to the template `collections.csv`. For a description of what should go in each field, see the "positional arguments" and "optional arguments" sections of the following command's output:
```bash
python3 rs_oaipmh_src.py multi --help
```

Also, note the following:
- `resource-dir`, `metadata-dir`, and `no-set-param` are optional (you may leave these fields blank in order to use the defaults)
- anything can go in the `no-set-param` field (a blank field is interpreted as `false`, and a non-blank field as `true`)