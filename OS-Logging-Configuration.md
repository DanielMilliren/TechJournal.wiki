# Introduction

As per a deliverable of Lab 2 of SEC-350, this page serves to explain various logging options in different operating systems and how to configure high-precision time on them.

## Time

In Xubuntu, the daemon with the job of logging everything is rsyslog, and the high-precision time format can be enabled by commenting out the following line in `/etc/rsyslog.conf`:

```
$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat
```

On Rocky Linux, the relevant line in `/etc/rsyslog.conf` that needs to be commented out is as follows:

```
module(load="builtin:omfile" Template="RSYSLOG_TraditionalFileFormat")
```

These are the ones on Xubuntu and Rocky Linux, but there are more Linux distributions than those.
