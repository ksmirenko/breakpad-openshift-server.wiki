## Deploying on OpenShift

This guide gives a detailed explanation on how to build yourself a Breakpad server.

1. Sign up or log in to your [OpenShift](https://www.openshift.com/) account.
2. Create a new Node.js (Latest) application module. Node.js 0.10 option seems to work as well.
3. Follow the instructions from OpenShift to configure your app. This stage is pretty straightforward.
4. Install and set up the [OpenShift Client Tools](https://developers.openshift.com/managing-your-applications/client-tools.html). You will need them to manage your app.
5. After you create an app, you will be given a ssh link to your app's git repository. Clone it, add the server's code, push, and your server will be deployed. If you want to set up CI, OpenShift gives [simple instructions](https://developers.openshift.com/managing-your-applications/continuous-integration.html) on how to do that.
6. You may now use the terminal to manage your app. For example, `rhc tail <app-name>` shows the log.
7. You may want to customize environment variables. The full list of variables used by Breakpad OpenShift Server is provided below.

## Environment variables used by this server

### OpenShift variables:
* OPENSHIFT_NODEJS_IP
* OPENSHIFT_NODEJS_PORT
* OPENSHIFT_SECRET_TOKEN
Documentation can be found [here](https://developers.openshift.com/languages/nodejs/environment-variables.html) and [here](https://developers.openshift.com/managing-your-applications/environment-variables.html).

### Custom variables:
* CALIPER_ADMIN_PASSWORD - password for logging in as "admin". If not set, generated randomly.
* CALIPER_API_KEY - API key for your server. If not set, generated randomly.
* CALIPER_SERVER_ROOT - some outdated root path variable. If not set, empty.