Getting Started
This page provides detailed instructions on how to install and use the speedtest-logger.

Installation
Clone this repository:
git clone https://github.com/cbabil/speedtest.git
Create a virtual environment:
python -m venv venv
Activate the virtual environment:
Windows:
venv\Scripts\activate
macOS and Linux:
source venv/bin/activate
Install the project in editable mode:
pip install -e .
Install the speedtest CLI tool. You can find instructions on the official Speedtest website: https://www.speedtest.net/apps/cli
Usage
speedtest-logger --help
Options
--template: The template to use for formatting the output. Defaults to json.
--schema: The JSON schema to use for validating the speedtest output. Defaults to speedtest/schemas/schemaV1.json.
--out: The destination for the output. Defaults to stdout.
--loglevel: The logging level. Defaults to INFO.
Examples
Run a speedtest and print the JSON output to the console:
speedtest-logger
Run a speedtest and save the output to a file named speedtest.log:
speedtest-logger --out speedtest.log
Run a speedtest and format the output using the influx template:
speedtest-logger --template influx