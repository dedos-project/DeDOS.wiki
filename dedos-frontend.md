# DeDOS Frontend

DeDOS comes equipped with a web frontend that allows for the running and visualization
of DeDOS applications:

![screenshot](frontend_screenshot.png)

## Prerequisites

To run DeDOS via the frontend webserver, an account must be set up which has passwordless
ssh access (via an ssh key) to all appicable nodes on the cluster.

In addition, all nodes must have DeDOS installed in the same location. Though it is possible
to perform this installation manually on all nodes, it is recommended that NFS is used to
ensure consistency across nodes, if possible.

Finally, when starting the global controller, the webserver assumes that a database
(suitable for usage with grafana) has been installed and initialized. Follow
the instructions [here](Database-Configuration) for database installation instructions.

**Note:** Modification of the configuration to remove the database usage from
the global controller is possible (and easy!). This option is explained below.

**Note:** The sample dfgs provided in the repo assume controller and runtimes
running on ip addresses in the range 192.168.0.2-9. Modify the provided DFGS
for your specific setup.

## Installation

Installing the DeDOS frontend requires only the nodejs-legacy package, installable with
```shell
$sudo apt-get install nodejs-legacy
```

Once node-js is installed, install the necessary node packages by changing to the
`frontend/` directory, and executing
```shell
$npm install
```

## Configuration

In the `frontend/` directory of the repository, there is a `config.js` file which
contains all of the necessary configuration information for running the DeDOS frontend.

Getting the setup running on your cluster should require only a few lines of modification.

First, modify the SSH configuration to match your username, the ssh port, and the location of
the ssh key enabling passwordless access to the cluster nodes:

```javascript
/** Username for SSH access to remote nodes */
config.user_name = "YOUR_USERNAME_HERE";
/** SSH key to access remote nodes without password */
config.ssh_key = `/home/${config.user_name}/.ssh/YOUR_SSH_KEY_HERE`
/** Port for SSH access to remote nodes */
config.ssh_port = 2324;
```

Second, change the directory where the DeDOS repository  is stored:

```javascript
/** Base directory used in subsequent directories */
config.remote_basedir = '/home/' + config.user_name + '/nfs/';
/** Directory to which DFGs are uploaded */
config.remote_dfg_dir = `${config.remote_basedir}/dedos_dfgs/`;
/** Directory containing DeDOS executables */
config.dedos_dir = `${config.remote_basedir}/Dedos/`;
```

Finally, an optional modification of the `controller_cmd` will remove the mysql
grafana integration, allowing the controller to run on machines without a configured database
```javascript
config.controller_cmd = function(json_file) {
        return `${this.dedos_dir}/${this.gc_exec} -j ${this.remote_dfg_dir}/${json_file} ` +
                       `-p ${this.gc_sock_port} -c ${this.gc_ctl_port} --init-db`; // Remove --init-db if desired
}
```

## DFG Config

DFGs for use through the webserver must be stored in the folder specified in:
```javascript
config.local_dfg_dir
```
which defaults to `./dfgs`

These DFGs will be copied to the remote nodes for use in DeDOS's execution.

**NOTE:** It is recommended to start up the global controller and at least one
runtime manually with a DFG to diagnose any potential issues before using the
webserver. The webserver does not provide much diagnostic information for errors
if starting the runtimes or global controller fails.

## Usage

To start the server, change directories to the `frontend/` repository directory,
then run:
```shell
node server
```
This will start a server listening on port 8000.

Once the server is started, navigate to the relevant webpage from a web browser.

To load a new DFG, hit `LOAD`. This will provide you with a list of all
dfgs in the configured folder with which DeDOS can be started.

**Note:** If the webserver detects an already-running instance of the global
controller on the IP address specified in the DFG, it will connect to that
controller configuration instead. The controller can then be stopped with the
`STOP` button, and the application can be reloaded to start anew.

Once the appropriate DFG has been loaded, hit `START` to begin the application's
execution.

Finally, to clone or remove a new instance of an MSU, right click on the MSU's icon.

**Note:** If the DFG specifies that an MSU cannot be cloned, or cannot be cloned
on the specific machine, the action may do nothing.

**Note:** If the global controller is configured to do dynamic scheduling,
(`DYN_SCHED` in `global_controller.mk`), it may remove an unnecessary MSU
before there is an opportunity for it to show up on the webpage. Set `DYN_SCHED=0`
in the makefile to disable this feature.
