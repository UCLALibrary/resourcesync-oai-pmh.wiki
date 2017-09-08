# High-level architecture

The software for both content providers and content aggregators is structured in the same way:
- a single Python script with dependencies that are installed via Pip
  - the script may be scheduled to be run via `cron`, for example
- configuration files for the script

# High-level description

- Process command-line arguments
- Issues HTTP GET requests to OAI-PMH data providers
- Process responses
- Write to files specified by command-line arguments

# Security considerations

The software will be run with elevated privileges in order to write files that can be served up. The software is intennded to be interacted with by either the system administrator, or some scheduling utility such as `cron`.

## Dependencies

The software depends on standard, widely-used Python modules available on PyPI.

The only exception is the primary dependency for content aggregators (py-resourcesync), developed primarily by software developers at LANL. There are numerous tests written for py-resourcesync, which is open sourced here: https://github.com/resourcesync/py-resourcesync.

# Target Audience and expected input

For content aggregators, the target audience (indented user) of the software is the administrator of a system that is to become a resourcesync hosting server. For example usage, see https://github.com/UCLALibrary/resourcesync-oai-pmh/wiki/Use-Case-Recipes; for detailed usage, please download the software, install dependencies, and run `python3 rs_oaipmh_src.py --help`.

# Destination and expected output

The expected output of the software is:
- INFO-level logging to STDOUT
- DEBUG-level logging to a file specified in the configuration
- ResourceSync documents (files) created or updated