# Overview

This page contains instructions to run the **fake-smtp-server** as a service on Ubuntu (tested on **Ubuntu 18.04 LTS**). This guide should be pursued after installing the **fake-smtp-server** as a global npm module **as root**.

# Systemd service

## Create the `fakesmtp.service` service unit
* `sudo vim /etc/systemd/system/fakesmtp.service` with the following content
```shell
[Unit]
Description=Fake SMTP service
After=network.target
StartLimitIntervalSec=0
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=fake-smtp-server

[Service]
Type=simple
Restart=always
RestartSec=1
ExecStart=/usr/local/bin/fake-smtp-server  # You can add extra options and arguments here

[Install]
WantedBy=multi-user.target
```

## Make the new service launch on startup
* `sudo systemctl enable fakesmtp.service`

## Start/Stop/Restart the service
* `sudo systemctl start fakesmtp.service`
* `sudo systemctl stop fakesmtp.service`
* `sudo systemctl restart fakesmtp.service`

# Logging

The output is recorded by default to `/var/log/syslog` but you can create a separate log file for your service (in this example, logs will be saved to `/var/log/fakesmtp.log`).

## Create a new **rsyslog** config file
* `sudo vim /etc/rsyslog.d/fakesmtp.conf` with the following content:
```shell
if $programname == 'fake-smtp-server' then /var/log/fakesmtp.log
& stop
```

## Restart **rsyslog** and then restart your shiny new fakesmtp service
* `systemctl restart rsyslog.service`
* `systemctl restart fakesmtp.service`
