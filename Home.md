# Welcome to the Breakpad OpenShift Server wiki!

This project is a minimalistic server for [Google Breakpad](https://chromium.googlesource.com/breakpad/breakpad). It collects minidumps and symbol files from applications that use Breakpad, and shows crash reports in human-readable form via a web interface.

This server is easy to deploy on [RedHat OpenShift platform](https://www.openshift.com/), but it can also be deployed anywhere else.

Breakpad OpenShift Server is a [fork](https://github.com/mickem/Caliper) of a [fork](https://github.com/rrohrer/Caliper) of the [Mini Breakpad Server](https://github.com/electron/mini-breakpad-server) project, which was originally intended to be a middle ground between nothing and [Socorro](https://wiki.mozilla.org/Socorro) (Mozilla's breakpad infrastructure). The latter is currently unmaintained, but you might want to check out [the project](https://github.com/mickem/Caliper) from which Breakpad OpenShift Server was directly forked, as the difference is very slight.

## More info
* [How to deploy on OpenShift](https://github.com/ksmirenko/breakpad-openshift-server/wiki/Deploying-on-OpenShift)
* [Client integration](https://github.com/ksmirenko/breakpad-openshift-server/wiki/Client-integration)

## External Links
* [Google Breakpad source and documentation](https://chromium.googlesource.com/breakpad/breakpad)
* [A general guide for Breakpad integration](http://zxstudio.org/blog/2014/10/28/integrating-google-breakpad/)
* [A guide to using Breakpad with Qt](https://github.com/JPNaude/dev_notes/wiki/Using-Google-Breakpad-with-Qt)
