#Installation (Optimizers) 

Follow the next steps in the machines where OpenNOP-SoloWAN daemon runs to install the modules that allow you to recover statistics (collector module) and execute commands (management module):

1. Download code from git repository:

      `git clone https://github.com/centeropenmiddleware/solowan-dashboard.git`

    `apt-get install autoconf autogen build-essential iptables libnetfilter-queue-dev libreadline-dev psmisc`

1. Install required packages:

        For Debian / Ubuntu:

        apt-get install nodejs sysstat

        For RedHat / Fedora / CentOS:

        yum install nodejs sysstat

    Copy scripts to install and read specifics flows in one optimizer (optimizer1):

    cp ./solowan-dashboard/optimizers/optimizer1/* /usr/local/sbin/

    Copy scripts to install and read specifics flows in another optimizer (optimizer2):

    cp ./solowan-dashboard/optimizers/optimizer2/* /usr/local/sbin/

    Run collector and management modules:

        For Debian / Ubuntu:

        ./solowan-dashboard/optimizers/collector/server_io.js &

        ./solowan-dashboard/optimizers/management/management.js &

        For RedHat / Fedora / CentOS:

        node ./solowan-dashboard/optimizers/collector/server_io.js &

        node ./solowan-dashboard/optimizers/management/management.js &

Configuration file of Collector Module (optimizers/collector/conf/conf.json)

You can edit this file to gather other data that will be proccess by the server. The format of the JSON file is the following:

    port: Port in which the data is served.
    serverConnections: List of paths in which the clients try to connect.
        path: Path of the connection.
        commands: Object that specifies the commands that will be executed.
            @key: ID of the variable.
            @value: Command associated to the key that will be executed.
    timeout: Time to wait between the execution of the defined commands.
    logfile: Path file to save logs.

Configuration file of Management Module (optimizers/management/conf/conf.json)

You can edit this file to modify the port and logfile of management module. The format of the JSON file is the following:

    port: Port in which the optimizer node is listening.
    logfile: Path file to save logs.

    Contact GitHub API Training Shop Blog About 

