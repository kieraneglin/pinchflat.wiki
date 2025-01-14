You can optionally use Pinchflat's Prometheus agent if you want to collect application metrics. Note that these are generic metrics more related to performance rather than being application-specific metrics about things like, say, video size on disk. I'm open to PRs if you want to [capture different metrics](https://hexdocs.pm/prom_ex/writing-promex-plugins.html)!

## Prerequisites

- Prometheus has been installed ([docs](https://prometheus.io/docs/prometheus/latest/installation/))
  - If you're on Unraid or another managed selfhosting platform, look for "Prometheus" in your server's app store
- Grafana has been installed ([docs](https://grafana.com/docs/grafana/latest/setup-grafana/installation/docker/))
  - If you're on Unraid or another managed selfhosting platform, look for "Grafana" in your server's app store
- Prometheus has been added as a datasource within Grafana ([docs](https://prometheus.io/docs/visualization/grafana/#creating-a-prometheus-data-source))

If you have trouble with any of these steps, please look for support within their respective communities

## Enabling

Set the `ENABLE_PROMETHEUS` environment variable to _any_ non-empty value. Metrics will then be made available at `/metrics` for Prometheus to consume. Then, update your Prometheus config to include Pinchflat:

```yaml
scrape_configs:
  - job_name: pinchflat
    static_configs:
      - targets: ['your.server.ip:8945']
```

## Grafana Dashboards

Assuming you've got Pinchflat and Prometheus talking to each other, there are some pre-made Grafana dashboards to simplify visualization. The ones to choose from are:

- `application.json`
- `beam.json` (the underlying Erlang virtual machine)
- `phoenix.json` (the web framework itself)
- `ecto.json` (the database connector)
- `oban.json` (the job runner)
- `phoenix_live_view.json` (the websocket tech that renders certain views)

Here's how to add them to Grafana:

- In Grafana, go to Connections > Data Sources > Select your Prometheus data source > take note of the "Name" field. We'll need this later
- Select the dashboard you want from [here](https://github.com/kieraneglin/pinchflat/tree/master/priv/grafana)
- If your data source name from above is anything EXCEPT `prometheus` you'll need to do some extra steps:
  - Copy the JSON for the dashboard into your editor of choice
  - Perform a find + replace. You want to find `"datasource": "prometheus"` and replace that with `"datasource": "<data source name from above>"`
- In Grafana, go to Dashboards > New > Import then paste in the JSON for the dashboard. Click "Load"
- Repeat for the other dashboards you're interested in!