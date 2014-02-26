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
     * Copy `examples/bosh-lite.yml` into your bosh-lite deployments folder (eg `/path/to/bosh-lite/deployments/logsearch.yml`
     * Edit `/path/to/bosh-lite/deployments/logsearch.yml` and ensure that `director_uuid:` matches the value you get from `bosh status`
     * Set your current deployment to `/path/to/bosh-lite/deployments/logsearch.yml` & deploy!
```
logsearch-boshrelease (       1) mrdavidlaing/Dev/logsearch-boshrelease$ bosh deployment ~/Dev/bosh-lite/deployments/logsearch.yml
Deployment set to `/Users/mrdavidlaing/Dev/bosh-lite/deployments/logsearch.yml'
logsearch-boshrelease (       1) mrdavidlaing/Dev/logsearch-boshrelease$ bosh -n deploy
Getting deployment properties from director...
Unable to get properties list from director, trying without it...
Compiling deployment manifest...

Director task 3

Preparing deployment
  binding deployment (00:00:00)                                                                     
  binding releases (00:00:00)                                                                       
  binding existing deployment (00:00:00)                                                            
  binding resource pools (00:00:00)                                                                 
  binding stemcells (00:00:00)                                                                      
  binding templates (00:00:00)                                                                      
  binding properties (00:00:00)                                                                     
  binding unallocated VMs (00:00:00)                                                                
  binding instance networks (00:00:00)                                                              
Done                    9/9 00:00:00                                                                

Preparing package compilation

Compiling packages
java7/1, logstash/1, redis/1        |                        | 0/4 00:00:09  ETA: --:--:-- 
... snip ...
  Started updating job elasticsearch_autoscale: elasticsearch_autoscale/0 (canary)
     Done updating job elasticsearch_autoscale: elasticsearch_autoscale/0 (canary) (00:00:43)
     Done updating job elasticsearch_autoscale (00:00:43)

Task 3 done

Started		2014-02-26 10:26:05 UTC
Finished	2014-02-26 10:30:47 UTC
Duration	00:04:42

Deployed `logsearch.yml' to `Bosh Lite Director'
```
  5.  See the vms in your deployment
```
$ bosh vms
Deployment `logsearch'

Director task 4

Task 4 done

+----------------------------+---------+---------------+-------------+
| Job/index                  | State   | Resource Pool | IPs         |
+----------------------------+---------+---------------+-------------+
| api/0                      | running | warden        | 10.244.2.2  |
| elasticsearch_autoscale/0  | running | warden        | 10.244.2.22 |
| elasticsearch_persistent/0 | running | warden        | 10.244.2.6  |
| ingestor/0                 | running | warden        | 10.244.2.14 |
| log_parser/0               | running | warden        | 10.244.2.18 |
| queue/0                    | running | warden        | 10.244.2.10 |
+----------------------------+---------+---------------+-------------+

VMs total: 6
```
  6. Open up ElasticHQ - [http://10.244.2.2/_plugin/HQ](http://10.244.2.2/_plugin/HQ)
  7. Run the tests
```
RESTCLIENT_LOG=stdout API_URL="http://10.244.2.2" INGESTOR_HOST="10.244.2.14" bundle exec rspec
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