kube-power turns Argo CD applications off and on, by hand or on a schedule, to free CPU and memory on Kubernetes clusters,
without ever deleting data. Stopping an app pauses its Argo CD auto-sync and scales its workloads to 0,
saving their replicas on them; starting puts everything back and turns auto-sync on again.

![Cards view](images/cards.png)

## Getting started

- [Quick start](Quick-start): kube-power running in five minutes
- [Installation](Installation): the Helm chart, the ingress, login, the protected apps
- [Upgrading](Upgrading)

## Configure

- [Clusters](Clusters): the cluster kube-power runs in and remote ones, where the Applications live
- [Stop and start](Stop-and-start): what each kind of app goes through, operator recipes, app of apps
- [Schedules](Schedules): turn apps off and on at given times
- [Notifications](Notifications): a message when a stop or a start fails (ntfy, Discord, Telegram, webhook)
- [Authentication](Authentication) and [roles](RBAC)
- [Security](Security): what kube-power can and cannot do
- [Metrics](Metrics)

## Use the UI

- [Cards view](Cards-view) (the default), [Table view](Table-view), [Nodes view](Nodes-view)
- [Administration page](Administration): the configuration in use, the clusters, the API keys, the logs

## Reference

- [Configuration](Configuration): every setting
- [Chart values](Chart-values)
- [API](API)
- [Permissions](Permissions): the Kubernetes permissions kube-power uses, one by one

## Help

- [Troubleshooting](Troubleshooting)
- [Development](Development)

---

_This page is generated from [docs/README.md](https://github.com/Arcanexus/kube-power/blob/main/docs/README.md): edit it there._
