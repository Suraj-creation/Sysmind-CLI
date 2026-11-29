<p align="center">
  <img src="docs/readme/project-art.webp" alt="System monitor with a disk platter and resource trace" width="220">
</p>

<h1 align="center">Sysmind</h1>

<p align="center"><strong>Inspect system health and maintenance from one Python command line.</strong></p>

Sysmind groups system monitoring, process inspection, disk usage, network diagnostics, and configuration under a single command. It also records historical measurements for later inspection.

## Try the CLI

From the repository root:

~~~bash
python -m pip install -e .
sysmind --help
~~~

Start with help for the command you want to use: `sysmind monitor --help`, `sysmind disk --help`, or `sysmind network --help`.

## Read the implementation

[Packaging and the console script](setup.py) · [Command parser](sysmind/cli.py).

## Author

Author: [Suraj Kumar](https://github.com/Suraj-creation).

[Previous README at this revision](https://github.com/Suraj-creation/Sysmind-CLI/blob/81dcb9953afaad8466780963fa39410074fe40fd/README.md).
