## Sending crash reports

Pass `http://<your-server-location>/crash_upload` as the first agrument to the the CrashReportSender::SendCrashReport function that Breakpad provides:

    CrashReportSender::SendCrashReport(L"http://<your-server-location>/crash_upload", params, dump_file_name, 0);

*Warning*: it is important that your client's SendCrashReport function call looks like this. For more details, see the [issue](https://github.com/ksmirenko/breakpad-openshift-server/issues/1). Eventually, this must be changed, so all help is welcome.

## Sending symbols

Send a POST request to your server at `http://<your-server-location>/symbol_upload` using Google's symupload tool.
