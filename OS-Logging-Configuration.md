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

The official documentation for rsyslog [regarding templates](https://www.rsyslog.com/doc/configuration/templates.html) list the reserved built-in templates in rsyslog. As per the [official doc page on the omfile module's ability to apply templates](https://www.rsyslog.com/doc/reference/parameters/omfile-template.html), the template directives used are as follows, where `<template name>` is the name of the template:

Advanced format:
```
module(load="builtin:omfile" Template="<template name>")
```

Legacy format:
```
$ActionFileDefaultTemplate <template name>
```

Both templates _will work_ in modern versions of rsyslog, but Legacy is discouraged, since as per the [page on the three configuration languages used by rsyslog](https://www.rsyslog.com/doc/configuration/conf_formats.html), legacy configurations are completely obsoleted by the basic and advanced configs, and advanced configs are recommended over basic configs.

Rsyslog, according to [the article "Does rsyslog run under Windows?" in the official rsyslog documentation](https://www.rsyslog.com/doc/faq/does-rsyslog-run-under-windows.html), is _not_ compatible with Windows, but _is_ compatible with Linux in general. A commercial version of rsyslog for Windows exists called WinSyslog, which is a commercial product of Adiscon, the primary sponsor of the rsyslog project.

(WIP)