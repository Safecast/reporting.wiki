Latest is 11.2.0, rob upgraded to 11.1.1 in https://github.com/Safecast/reporting/blob/main/Dockerfile.grafana#L1

https://github.com/grafana-toolbox/panodata-map-panel is no longer maintained and only tested to grafana 9. May need to switch panels or fork panodata to support grafana 11.

Unclear if new ES is connected or not. Can't seem to find the data source configuration on new grafana.

Looks like new grafana doesn't recoginize us as org admins anymore. I can still get into the old admin account, so using that to update the ES connection.

Opened https://github.com/Safecast/reporting/pull/13 for dev updates.