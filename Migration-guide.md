> ☝️ Before starting, ensure to create a [backup of ReportPortal](https://reportportal.io/docs)

> The previous versions of the migrations are located [here](https://github.com/reportportal/reportportal/wiki)

# Migration to v24.1

1. Review changes by comparing GitHub release tags: [reportportal-23.2.0...reportportal-24.1.0](https://github.com/reportportal/kubernetes/compare/reportportal-23.2.0...reportportal-24.1.0)
2. Merge changes from [master](https://github.com/reportportal/kubernetes/tree/master) branch to your own repository or local files.
3. Change your own `values.yaml` regarding new values and image versions. Release 24.1 changes:
   - Service API has the new [pattern analysis and immediate IA configuration](https://github.com/reportportal/kubernetes/blob/reportportal-24.1.0/reportportal/values.yaml#L122-L128) values.
   - Service API [values](https://github.com/reportportal/kubernetes/blob/reportportal-24.1.0/reportportal/values.yaml#L118-L120) sets the frequency of launching the CRON, which terminates the launches if they remain in an 'in-progress' state for an extended period.
   - Service Jobs included a new [CRON jobs to cleaning events](https://github.com/reportportal/kubernetes/blob/reportportal-24.1.0/reportportal/values.yaml#L281-L282) values.
   - All the ReportPortal services changed images to new `5.11.0` versions. Check the [dockerhub](https://hub.docker.com/u/reportportal).
4. Upgrade ReportPortal using the following command:
    - Local path:
   ```bash
   helm upgrade --install my-release ./reportportal
   ```
   - From the Helm Chart repository:
   ```bash
   ## Add and update ReportPortal repository
   helm repo add reportportal https://reportportal.io/kubernetes
   helm repo update reportportal
   

   helm upgrade --install my-release reportportal/reportportal
   ```