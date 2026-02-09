# Introduction

As per a deliverable of Lab 2 of SEC-350, this page serves to explain various logging options in different operating systems and how to configure high-precision time on them.

## Timestamp information

In Xubuntu, the daemon with the job of logging everything is rsyslog, so precise timestamps can be enabled by commenting out the following line in `/etc/rsyslog.conf`:

```
$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat
```

On Rocky Linux, the relevant line in `/etc/rsyslog.conf` that needs to be commented out is as follows:

```
module(load="builtin:omfile" Template="RSYSLOG_TraditionalFileFormat")
```

These are the ones on Xubuntu and Rocky Linux, but there are more Linux distributions than those. In general, _rsyslog_ works with Linux in general, and an article for _Baeldung_ written by Adeyomola Kazeem and reviewed by Korbin Brown on the topic is linked below:

* [Changing Date Format in Syslog](https://www.baeldung.com/linux/syslog-change-date-format)

According to Kazeem's article:

The low precision format is marked by the usage of the following reserved templates:

```
RSYSLOG_TraditionalFileFormat
RSYSLOG_TraditionalForwardFormat
```

The high precision format, however, is used by the following reserved templates:

```
RSYSLOG_FileFormat
RSYSLOG_ForwardFormat
```

(WIP)