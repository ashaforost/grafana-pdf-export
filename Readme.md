# Grafana PDF exporter

Extensions used:

https://github.com/mahendrapaipuri/grafana-dashboard-reporter-app

https://github.com/grafana/grafana-image-renderer

### Build and run the poject

```
docker build --no-cache docker-grafana

docker-compose up -d

```

The build uses a grafana image with chromium installed. Chromium is needed for the pdf report generator as a headless browser.

### 
Access grafana via http://localhost:3000

Navigate to Home -> Administration -> Users and access -> Service accounts and create a service account for the pdf-exporter extension.

Go to grafana/provisioning/plugins/reporter_provision.yaml and pass the service account token to the `saToken` parameter.

Restart grafana services to pick up the change. 

You should see the following grafana log:

```
logger=plugins.registration t=2026-02-10T15:12:56.492913091Z level=info msg="Plugin registered" pluginId=mahendrapaipuri-dashboardreporter-app

logger=plugin.store t=2026-02-10T15:12:56.492928008Z level=info msg="Plugins loaded" count=56 duration=65.810209ms


```


Further plugin configuration can be accessed via http://localhost:3000/plugins/mahendrapaipuri-dashboardreporter-app 

### Generating reports


In order to generate a report, use the followign API:

`http://localhost:3000/api/plugins/mahendrapaipuri-dashboardreporter-app/resources/report?dashUid=<UID of dashboard>`


Further information can be found here: https://github.com/mahendrapaipuri/grafana-dashboard-reporter-app/blob/main/src/README.md 

