### Deploy logsearch-boshrelease onto a local bosh-lite VM
1.  [Install bosh-lite](https://github.com/cloudfoundry/bosh-lite#installation) - this guide assumes use of the [Virtualbox provider](https://github.com/cloudfoundry/bosh-lite#using-the-virtualbox-provider).  It takes about 30 min to download everything on a reasonable internet connection

At the end of this process you should be able to run `bosh status` and see something like:
```
bosh-lite (       2) mrdavidlaing/Dev/bosh-lite$ bosh status
Config
             /Users/mrdavidlaing/.bosh_config

Director
  Name       Bosh Lite Director
  URL        https://192.168.50.4:25555
  Version    1.5.0.pre.1657 (14bc162c)
  User       admin
  UUID       51abcb52-334e-44a8-8f3d-00d2c271919e
  CPI        warden
  dns        disabled
  compiled_package_cache enabled (provider: local)
  snapshots  disabled
```

2.  Clone logsearch-boshrelease (this repo)
  1. `cd /path/to/logsearch-boshrelease`
  2. Add the latest warden stemcell (base image)
     * `$ bosh public stemcells --full` will give you the download urls
     * `bosh upload stemcell https://bosh-jenkins-artifacts.s3.amazonaws.com/bosh-stemcell/warden/bosh-stemcell-40-warden-boshlite-ubuntu.tgz` will add the a stemcell to your bosh-lite environment
     * 
```
$ bosh stemcells

+-----------------------------+---------+-----------------------------------------------+
| Name                        | Version | CID                                           |
+-----------------------------+---------+-----------------------------------------------+
| bosh-warden-boshlite-ubuntu | 40      | stemcell-178b0ad1-97ce-4e4a-a07c-4444488080e5 |
+-----------------------------+---------+-----------------------------------------------+

(*) Currently in-use

Stemcells total: 1
```

  3.  Upload the latest logsearch-boshrelease
```
$ bosh -n upload release releases/logsearch-2.yml
```
  4.  Create a deployment of this release
```
```
  5.  See the vms in your deployment
```
$ bosh vms
```
  6. Open up ElasticHQ - [http://10.2.2/_plugins/HQ](http://10.2.2/_plugins/HQ)
  7. Run the tests
```
bundle exec rspec
```

### Create a dev release
1.  Install [`bosh-gen`](https://github.com/cloudfoundry-community/bosh-gen)
```
gem install bosh-gen
```
2.  Make changes (eg, bosh-gen job my-new-job)
3.  Create a dev release
```
bosh -n create release --force
```
4.  Upload your new dev release
```
bosh -n upload release
```
5.  Deploy your new dev release
```
bosh -n deploy
```

### Publish a final release
1.  Commit all changes, upload all blobs etc
```
$ bosh create release --final
```
2.  Commit final release
3.  This should trigger the [logsearch build pipeline](http://jenkins.cityindex.logsearch.io/view/logsearch-cluster/)