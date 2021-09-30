# Reporting Synchronizer Configuration

The `report-syncers.sh` script is a simple tool that collects OData Synchronizer configurations from multiple instances of DHuS, puts them in a table and uploads them to an online site.

## Principles

The tool works in three stages:

1. _Collect synchronizer configuration from all instances._ This step requires a DHuS account with sufficient privileges.

2. _Extract the required attributes_ from XML obtained in step 1 and compile a table. The current version supports only markdown format used by Jira.

3. _Upload the new table_ to a specified Jira issue. This requires a sufficiently privileged account in the target Jira instance, and an API access token configured for that account. The new table is intentionally uploaded as a new comment rather than an update to an existing comment. That way the history is viewed more easily, at least in a normally-sized Relay site.

## Installation

The script can be [downloaded](https://github.com/CESNET/DHuSTools/blob/master/report-syncers.sh) one-off from GitHub, or cloned with the whole DHuSTools suite, which is recommended:

```
git clone https://github.com/CESNET/DHuSTools.git
cd DHuSTools
```

## Running

The tool is intended to be run regularly by `cron`. Proper attributes must be passed, either from command line options or from a configuration file. The latest output of the script is stored (default path is `/var/tmp/report-syncers/`) and updates are only uploaded if the new version differs from the previously stored one. A typical `crontab` line will look like this:

```
35 * * * * cd ~/DHuSTools;git pull;./report-syncers.sh || true
```
This will check for synchronizer configuration changes every hour at the 35th minute.

## Configuration

### MUST Configure

There are four things you MUST configure before you can hope the script will work for you:

* You need an **account in all DHuS instances** you want to monitor. The account must have _System Manager_ rights, otherwise it won't be able to even read the synchronizer configuration. The best way to configure access is with a `.netrc` file.

* You need to provide a **list of DHuS instances** to monitor. This comes as a separate file with paths to the `synchronizers?` query, one per line. The default location for the file is `./.remote_syncers`, i.e., it is expected in the local directory where the script runs. This is an example of a remotes list file:

```
https://be1.dhr.cesnet.cz/dhus/odata/v1/Synchronizers?
https://be2.dhr.cesnet.cz/dhus/odata/v1/Synchronizers?
```
* You need to specify the **target Jira issue** API by URL. The issue must already exist! For example:

```
https://serco-copernicus.atlassian.net/rest/api/2/issue/EDR-4/comment
```
* You need to [**create an API token**](https://support.atlassian.com/atlassian-account/docs/manage-api-tokens-for-your-atlassian-account/) for your Atlassian account and **configure Jira access**, which is best done with the `.netrc` file.

### How to Configure

1. Your logon details for DHuS and Jira MUST go to `.netrc`. It is a standard UNIX config file, amply documented with [`man` pages](https://man.cx/netrc(4)). Internet utilities such as `curl` look for the file at `$HOME/.netrc`. Please refer to documentation for full syntax. For simple use follow the following example:
``` netrc
machine relay1.example.com
login monitoring
password <your_password_at_this_machine>

machine relay2.example.com
login monitoring
password <your_password_at_this_machine>

machine serco-copernicus.atlassian.net
login <registered_e-mail_address>
password <your_API_token>
```
2. The list of your DHuS instances MUST go in a separate file. Use either the default name and location (`./.remote_syncers` relative to where you run the script from) or specify your own.
3. The Jira issue URL must be specified either with option `-j`, or through a config file
4. Other runtime options may be specified from command line, and even more can be influenced if you use a config file. Find a [blank config file](https://github.com/CESNET/DHuSTools/blob/master/report-syncers.conf) alongside the [`report-syncers.sh` script](https://github.com/CESNET/DHuSTools/blob/master/report-syncers.sh) if you install from [GitHub](https://github.com/CESNET/DHuSTools). The configuration file may be located either in `/etc/report-syncers.conf`, or in `~/.report-syncers.conf`, or in any non-standard location specified with option `-c`.

## Support

The tool is supported by CESNET, the Czech DataHub Relay. Use [GitHub Issues](https://github.com/CESNET/DHuSTools/issues) to report problems, suggestions, or ask for support.