This tutorial explains how a user could interact with Bedrock API from his local console. Our airflow plugin example follows this tutorial from `Authentication` to `Training Pipelines - Run` to create the necessary hooks and operators for scheduling end-to-end jobs on Bedrock. Customers are free to customize the plugin according to their own airflow needs.

# Authenticate

User can authenticate by providing a login token using `GET /v1/auth/login`

```
curl -X GET \
  https://api.bdrk.ai/v1/auth/login \
  --user user@bdrk.ai
```

<details><summary>Response</summary>
<p>

```
{
    "access_token": "*********",
    "expires_in": 86400,
    "token_type": "Bearer",
    "expires_at": 1557887282
}
```
</p>
</details>

This wiki page gives a standard user flow to use the Bedrock platform using APIs. You need the access token to authenticate with all the APIs. 

# Training Pipelines

## Create

You can create a training pipeline from a private git repository using `POST /v1/pipeline`

```
curl -X POST \
  https://api.bdrk.ai/v1/pipeline/ \
  -H 'Authorization: Bearer *********' \
  -H 'Cache-Control: no-cache' \
  -H 'Content-Type: application/json' \
  -d '{
	"name": "(Private) We will wine with winning wine 🍷!",
	"uri": "https://github.com/basisai/span-example.git",
	"ref": "master",
	"username": "[GitHub user name]",
	"password": "[Github token]"
}'
```

<details><summary>Response</summary>
<p>

```
{
    "pipeline_id": "36e3668d-8bc2-4f58-a48b-5ca02b6c53b8",
    "public_id": "private-we-will-wine-with-winning-wine-edca9ce1",
    "created_at": "Tue, 14 May 2019 02:42:35 GMT",
    "updated_at": "Tue, 14 May 2019 02:42:35 GMT",
    "pipeline_name": "(Private) We will wine with winning wine 🍷!",
    "pipeline_source": {
        "commit": "c3a042deb7285ad40665770f4951fcf8fde91046",
        "ref": "master",
        "uri": "https://github.com/basisai/span-example.git"
    },
    "default_script_parameters": {
        "ALPHA": "0.5",
        "L1_RATIO": "0.5"
    },
    "secret_names": [
        "DUMMY_SECRET_A",
        "DUMMY_SECRET_B"
    ]
}
```
</p>
</details>

## Run

After creating a training pipeline, user can create a run for a specific training pipeline. To run a pipeline, first you need to have been assigned an `environment_public_id`. You can get the list of environments associated with user using `GET /v1/environment`

```
curl -X GET \
  https://api.bdrk.ai/v1/environment/ \
  -H 'Authorization: Bearer *********' \
  -H 'Host: api.bdrk.ai' \
  -H 'cache-control: no-cache'
```
<details><summary>Response</summary>
<p>

```
[
    {
        "entity_id": "25cbe6bf-eeb8-42d2-8c0b-6b951694e57b",
        "public_id": "test-environment-1",
        "training_context_id": "test1-production-training",
        "deployment_context_id": "test1-production-deployment",
        "created_at": "Tue, 14 May 2019 02:28:55 GMT",
        "updated_at": "Tue, 14 May 2019 02:28:55 GMT",
        "deployment_ingress_base_domain": "test1.bdrk.ai"
    },
    {
        "entity_id": "e810a070-7a7f-429a-9768-39fef8ea49e1",
        "public_id": "test-environment-2",
        "training_context_id": "test2-production-training",
        "deployment_context_id": "test2-production-deployment",
        "created_at": "Tue, 14 May 2019 02:28:55 GMT",
        "updated_at": "Tue, 14 May 2019 02:28:55 GMT",
        "deployment_ingress_base_domain": "test2.bdrk.ai"
    }
]
```
</p>
</details>

Now you can use create a training pipeline run using `POST /v1/pipeline/{pipeline_public_id}/run`

```
curl -X POST \
  https://api.bdrk.ai/v1/pipeline/private-we-will-wine-with-winning-wine-edca9ce1/run/ \
  -H 'Authorization: Bearer *********' \
  -H 'Content-Type: application/json' \
  -H 'cache-control: no-cache' \
  -d '{
    "environment_public_id": "your-environment"
    "resources": {
      "cpu": "4",
      "memory": "8G"
    },
    "script_parameters": {
      "ALPHA": "0.5",
      "L1_RATIO": "0.5"
    },
    "secrets_override": {
      "DUMMY_SECRET_A": "FILL_ME_IN",
      "DUMMY_SECRET_B": "FILL_ME_IN"
    } 
  }'
```

<details><summary>Response</summary>
<p>

```
{
    "run_id": "7ae126fb-7416-4953-9d90-234f241f9d94",
    "created_at": "Tue, 14 May 2019 03:08:11 GMT",
    "updated_at": "Tue, 14 May 2019 03:08:11 GMT",
    "pipeline": {
        "pipeline_id": "36e3668d-8bc2-4f58-a48b-5ca02b6c53b8",
        "public_id": "private-we-will-wine-with-winning-wine-edca9ce1",
        "created_at": "Tue, 14 May 2019 02:42:35 GMT",
        "updated_at": "Tue, 14 May 2019 02:42:35 GMT",
        "pipeline_name": "(Private) We will wine with winning wine 🍷!",
        "pipeline_source": {
            "commit": "c3a042deb7285ad40665770f4951fcf8fde91046",
            "ref": "master",
            "uri": "https://github.com/basisai/span-example.git"
        },
        "default_script_parameters": {
            "ALPHA": "0.5",
            "L1_RATIO": "0.5"
        },
        "secret_names": [
            "DUMMY_SECRET_A",
            "DUMMY_SECRET_B"
        ]
    },
    "script_parameters": {
        "ALPHA": "0.5",
        "L1_RATIO": "0.5"
    },
    "metrics": {},
    "resources": {
        "cpu": "2",
        "memory": "4G",
        "ephemeral_storage": "8G"
    },
    "status": "Accepted",
    "environment": {
        "environment_id": "8096071f-7bb5-4bc1-a3bb-89a9c30bfebf",
        "public_id": "canary-dev",
        "training_context_id": "your-environment-training",
        "deployment_context_id": "your-environment-deployment",
        "created_at": "Tue, 14 May 2019 02:19:09 GMT",
        "updated_at": "Tue, 14 May 2019 02:19:09 GMT"
    },
    "run_source_commit": "c3a042deb7285ad40665770f4951fcf8fde91046"
}
```
</p>
</details>

You can get information about the training pipeline run, including its status using `GET /v1/run/{run_id}`

```
curl -X GET \
   https://api.bdrk.ai/v1/run/7ae126fb-7416-4953-9d90-234f241f9d94 \
  -H 'Authorization: Bearer *********' \
  -H 'Content-Type: application/json'
```

<details><summary>Response</summary>
<p>

```
{
    "run_id": "7ae126fb-7416-4953-9d90-234f241f9d94",
    "created_at": "Tue, 14 May 2019 03:08:11 GMT",
    "updated_at": "Tue, 14 May 2019 03:08:11 GMT",
    "pipeline": {
        "pipeline_id": "36e3668d-8bc2-4f58-a48b-5ca02b6c53b8",
        "public_id": "private-we-will-wine-with-winning-wine-edca9ce1",
        "created_at": "Tue, 14 May 2019 02:42:35 GMT",
        "updated_at": "Tue, 14 May 2019 02:42:35 GMT",
        "pipeline_name": "(Private) We will wine with winning wine 🍷!",
        "pipeline_source": {
            "commit": "c3a042deb7285ad40665770f4951fcf8fde91046",
            "ref": "master",
            "uri": "https://github.com/basisai/span-example.git"
        },
        "default_script_parameters": {
            "ALPHA": "0.5",
            "L1_RATIO": "0.5"
        },
        "secret_names": [
            "DUMMY_SECRET_A",
            "DUMMY_SECRET_B"
        ]
    },
    "script_parameters": {
        "ALPHA": "0.5",
        "L1_RATIO": "0.5"
    },
    "metrics": {
        "R2": 0.1167208017698459,
        "MAE": 0.6304206944312697,
        "RMSE": 0.8234937581487981,
        "binary_classifier_chart": [
            {
                "fn": 0,
                "fp": 1010,
                "tn": 0,
                "tp": 254,
                "threshold": 0
            },
            {
                "fn": 0,
                "fp": 1010,
                "tn": 0,
                "tp": 254,
                "threshold": 0.05
            },
            {
                "fn": 0,
                "fp": 1010,
                "tn": 0,
                "tp": 254,
                "threshold": 0.1
            },
            {
                "fn": 0,
                "fp": 1010,
                "tn": 0,
                "tp": 254,
                "threshold": 0.15000000000000002
            },
            {
                "fn": 0,
                "fp": 1010,
                "tn": 0,
                "tp": 254,
                "threshold": 0.2
            },
            {
                "fn": 0,
                "fp": 1010,
                "tn": 0,
                "tp": 254,
                "threshold": 0.25
            },
            {
                "fn": 0,
                "fp": 1010,
                "tn": 0,
                "tp": 254,
                "threshold": 0.30000000000000004
            },
            {
                "fn": 0,
                "fp": 1010,
                "tn": 0,
                "tp": 254,
                "threshold": 0.35000000000000003
            },
            {
                "fn": 0,
                "fp": 1010,
                "tn": 0,
                "tp": 254,
                "threshold": 0.4
            },
            {
                "fn": 0,
                "fp": 1010,
                "tn": 0,
                "tp": 254,
                "threshold": 0.45
            },
            {
                "fn": 0,
                "fp": 1010,
                "tn": 0,
                "tp": 254,
                "threshold": 0.5
            },
            {
                "fn": 2,
                "fp": 972,
                "tn": 38,
                "tp": 252,
                "threshold": 0.55
            },
            {
                "fn": 97,
                "fp": 268,
                "tn": 742,
                "tp": 157,
                "threshold": 0.6000000000000001
            },
            {
                "fn": 254,
                "fp": 1,
                "tn": 1009,
                "tp": 0,
                "threshold": 0.65
            },
            {
                "fn": 254,
                "fp": 0,
                "tn": 1010,
                "tp": 0,
                "threshold": 0.7000000000000001
            },
            {
                "fn": 254,
                "fp": 0,
                "tn": 1010,
                "tp": 0,
                "threshold": 0.75
            },
            {
                "fn": 254,
                "fp": 0,
                "tn": 1010,
                "tp": 0,
                "threshold": 0.8
            },
            {
                "fn": 254,
                "fp": 0,
                "tn": 1010,
                "tp": 0,
                "threshold": 0.8500000000000001
            },
            {
                "fn": 254,
                "fp": 0,
                "tn": 1010,
                "tp": 0,
                "threshold": 0.9
            },
            {
                "fn": 254,
                "fp": 0,
                "tn": 1010,
                "tp": 0,
                "threshold": 0.9500000000000001
            }
        ]
    },
    "resources": {
        "cpu": "2",
        "memory": "4G",
        "ephemeral_storage": "8G"
    },
    "status": "Queued",
    "environment": {
        "environment_id": "8096071f-7bb5-4bc1-a3bb-89a9c30bfebf",
        "public_id": "your-environment",
        "training_context_id": "your-environment-training",
        "deployment_context_id": "your-environment-deployment",
        "created_at": "Tue, 14 May 2019 02:19:09 GMT",
        "updated_at": "Tue, 14 May 2019 02:19:09 GMT"
    },
    "run_source_commit": "c3a042deb7285ad40665770f4951fcf8fde91046"
}
```
</p>
</details>

## Retrieve logs
Users can logs for a specific training pipeline run using `/v1/feature_pipeline_run/{run_id}/log`

```
curl -X GET \
  https://api.bdrk.ai/v1/training_run/5b9aa99e-2f2d-4e77-971c-3d35178a8c01/log \
  -H 'Authorization: Bearer *********' \
  -H 'Cache-Control: no-cache' \
```

<details><summary>Response</summary>
<p>

```
[BDRK] Log stream started

Collecting scikit-learn==0.20.2 (from -r requirements-train.txt (line 1))
  Downloading https://files.pythonhosted.org/packages/90/de/6c4c572d39db91104a31e5b1559df4712f241cdf3f6206f49954adaa942c/scikit_learn-0.20.2-cp37-cp37m-manylinux1_x86_64.whl (5.4MB)
Collecting pandas==0.23.4 (from -r requirements-train.txt (line 2))
  Downloading https://files.pythonhosted.org/packages/67/a7/12261a51ac2e7be4c698ca27cbe364ca5f16d64999456ee47ea8c7b44417/pandas-0.23.4-cp37-cp37m-manylinux1_x86_64.whl (8.8MB)
Collecting numpy==1.16.0 (from -r requirements-train.txt (line 3))
  Downloading https://files.pythonhosted.org/packages/3d/10/62224c551acfd3a3583ad16d1e0f1c9e9c333e74479dc51977c31836119c/numpy-1.16.0-cp37-cp37m-manylinux1_x86_64.whl (17.3MB)
Collecting requests==2.21.0 (from -r requirements-train.txt (line 4))
  Downloading https://files.pythonhosted.org/packages/7d/e3/20f3d364d6c8e5d2353c72a67778eb189176f08e873c9900e10c0287b84b/requests-2.21.0-py2.py3-none-any.whl (57kB)
Collecting scipy>=0.13.3 (from scikit-learn==0.20.2->-r requirements-train.txt (line 1))
  Downloading https://files.pythonhosted.org/packages/5d/bd/c0feba81fb60e231cf40fc8a322ed5873c90ef7711795508692b1481a4ae/scipy-1.3.0-cp37-cp37m-manylinux1_x86_64.whl (25.2MB)
Collecting pytz>=2011k (from pandas==0.23.4->-r requirements-train.txt (line 2))
  Downloading https://files.pythonhosted.org/packages/3d/73/fe30c2daaaa0713420d0382b16fbb761409f532c56bdcc514bf7b6262bb6/pytz-2019.1-py2.py3-none-any.whl (510kB)
Collecting python-dateutil>=2.5.0 (from pandas==0.23.4->-r requirements-train.txt (line 2))
  Downloading https://files.pythonhosted.org/packages/41/17/c62faccbfbd163c7f57f3844689e3a78bae1f403648a6afb1d0866d87fbb/python_dateutil-2.8.0-py2.py3-none-any.whl (226kB)
Collecting chardet<3.1.0,>=3.0.2 (from requests==2.21.0->-r requirements-train.txt (line 4))
  Downloading https://files.pythonhosted.org/packages/bc/a9/01ffebfb562e4274b6487b4bb1ddec7ca55ec7510b22e4c51f14098443b8/chardet-3.0.4-py2.py3-none-any.whl (133kB)
Collecting idna<2.9,>=2.5 (from requests==2.21.0->-r requirements-train.txt (line 4))
  Downloading https://files.pythonhosted.org/packages/14/2c/cd551d81dbe15200be1cf41cd03869a46fe7226e7450af7a6545bfc474c9/idna-2.8-py2.py3-none-any.whl (58kB)
Collecting urllib3<1.25,>=1.21.1 (from requests==2.21.0->-r requirements-train.txt (line 4))
  Downloading https://files.pythonhosted.org/packages/01/11/525b02e4acc0c747de8b6ccdab376331597c569c42ea66ab0a1dbd36eca2/urllib3-1.24.3-py2.py3-none-any.whl (118kB)
Collecting certifi>=2017.4.17 (from requests==2.21.0->-r requirements-train.txt (line 4))
  Downloading https://files.pythonhosted.org/packages/60/75/f692a584e85b7eaba0e03827b3d51f45f571c2e793dd731e598828d380aa/certifi-2019.3.9-py2.py3-none-any.whl (158kB)
Collecting six>=1.5 (from python-dateutil>=2.5.0->pandas==0.23.4->-r requirements-train.txt (line 2))
  Downloading https://files.pythonhosted.org/packages/73/fb/00a976f728d0d1fecfe898238ce23f502a721c0ac0ecfedb80e0d88c64e9/six-1.12.0-py2.py3-none-any.whl
Installing collected packages: numpy, scipy, scikit-learn, pytz, six, python-dateutil, pandas, chardet, idna, urllib3, certifi, requests
Successfully installed certifi-2019.3.9 chardet-3.0.4 idna-2.8 numpy-1.16.0 pandas-0.23.4 python-dateutil-2.8.0 pytz-2019.1 requests-2.21.0 scikit-learn-0.20.2 scipy-1.3.0 six-1.12.0 urllib3-1.24.3
You are using pip version 19.0.2, however version 19.1.1 is available.
You should consider upgrading via the 'pip install --upgrade pip' command.
2019-05-23 09:55:23 WARN  NativeCodeLoader:62 - Unable to load native-hadoop library for your platform... using builtin-java classes where applicable
2019-05-23 09:55:24 INFO  SparkContext:54 - Running Spark version 2.4.0
2019-05-23 09:55:24 INFO  SparkContext:54 - Submitted application: SimpleApp
2019-05-23 09:55:24 INFO  SecurityManager:54 - Changing view acls to: root
2019-05-23 09:55:24 INFO  SecurityManager:54 - Changing modify acls to: root
2019-05-23 09:55:24 INFO  SecurityManager:54 - Changing view acls groups to: 
2019-05-23 09:55:24 INFO  SecurityManager:54 - Changing modify acls groups to: 
2019-05-23 09:55:24 INFO  SecurityManager:54 - SecurityManager: authentication disabled; ui acls disabled; users  with view permissions: Set(root); groups with view permissions: Set(); users  with modify permissions: Set(root); groups with modify permissions: Set()
2019-05-23 09:55:25 INFO  Utils:54 - Successfully started service 'sparkDriver' on port 8123.
2019-05-23 09:55:25 INFO  SparkEnv:54 - Registering MapOutputTracker
2019-05-23 09:55:25 INFO  SparkEnv:54 - Registering BlockManagerMaster
2019-05-23 09:55:25 INFO  BlockManagerMasterEndpoint:54 - Using org.apache.spark.storage.DefaultTopologyMapper for getting topology information
2019-05-23 09:55:25 INFO  BlockManagerMasterEndpoint:54 - BlockManagerMasterEndpoint up
2019-05-23 09:55:25 INFO  DiskBlockManager:54 - Created local directory at /tmp/blockmgr-e1f0fb03-8ce2-49bf-a110-82bd603439c1
2019-05-23 09:55:25 INFO  MemoryStore:54 - MemoryStore started with capacity 366.3 MB
2019-05-23 09:55:25 INFO  SparkEnv:54 - Registering OutputCommitCoordinator
2019-05-23 09:55:25 INFO  log:192 - Logging initialized @3005ms
2019-05-23 09:55:25 INFO  Server:351 - jetty-9.3.z-SNAPSHOT, build timestamp: unknown, git hash: unknown
2019-05-23 09:55:25 INFO  Server:419 - Started @3103ms
2019-05-23 09:55:25 INFO  AbstractConnector:278 - Started ServerConnector@6dc312a{HTTP/1.1,[http/1.1]}{0.0.0.0:4040}
2019-05-23 09:55:25 INFO  Utils:54 - Successfully started service 'SparkUI' on port 4040.
2019-05-23 09:55:25 INFO  ContextHandler:781 - Started o.s.j.s.ServletContextHandler@7f4410b{/jobs,null,AVAILABLE,@Spark}
2019-05-23 09:55:25 INFO  ContextHandler:781 - Started o.s.j.s.ServletContextHandler@25cca68a{/jobs/json,null,AVAILABLE,@Spark}
2019-05-23 09:55:25 INFO  ContextHandler:781 - Started o.s.j.s.ServletContextHandler@5ec7d740{/jobs/job,null,AVAILABLE,@Spark}
2019-05-23 09:55:25 INFO  ContextHandler:781 - Started o.s.j.s.ServletContextHandler@3bf30db4{/jobs/job/json,null,AVAILABLE,@Spark}
2019-05-23 09:55:25 INFO  ContextHandler:781 - Started o.s.j.s.ServletContextHandler@7b4b14b6{/stages,null,AVAILABLE,@Spark}
2019-05-23 09:55:25 INFO  ContextHandler:781 - Started o.s.j.s.ServletContextHandler@1b56a148{/stages/json,null,AVAILABLE,@Spark}
2019-05-23 09:55:25 INFO  ContextHandler:781 - Started o.s.j.s.ServletContextHandler@960a7a7{/stages/stage,null,AVAILABLE,@Spark}
2019-05-23 09:55:25 INFO  ContextHandler:781 - Started o.s.j.s.ServletContextHandler@27e26640{/stages/stage/json,null,AVAILABLE,@Spark}
2019-05-23 09:55:25 INFO  ContextHandler:781 - Started o.s.j.s.ServletContextHandler@2b33a084{/stages/pool,null,AVAILABLE,@Spark}
2019-05-23 09:55:25 INFO  ContextHandler:781 - Started o.s.j.s.ServletContextHandler@6d845165{/stages/pool/json,null,AVAILABLE,@Spark}
2019-05-23 09:55:25 INFO  ContextHandler:781 - Started o.s.j.s.ServletContextHandler@624d080c{/storage,null,AVAILABLE,@Spark}
2019-05-23 09:55:25 INFO  ContextHandler:781 - Started o.s.j.s.ServletContextHandler@56a9b263{/storage/json,null,AVAILABLE,@Spark}
2019-05-23 09:55:25 INFO  ContextHandler:781 - Started o.s.j.s.ServletContextHandler@60a80fb2{/storage/rdd,null,AVAILABLE,@Spark}
2019-05-23 09:55:25 INFO  ContextHandler:781 - Started o.s.j.s.ServletContextHandler@2f6875bb{/storage/rdd/json,null,AVAILABLE,@Spark}
2019-05-23 09:55:25 INFO  ContextHandler:781 - Started o.s.j.s.ServletContextHandler@256f0532{/environment,null,AVAILABLE,@Spark}
2019-05-23 09:55:25 INFO  ContextHandler:781 - Started o.s.j.s.ServletContextHandler@3e4e8156{/environment/json,null,AVAILABLE,@Spark}
2019-05-23 09:55:25 INFO  ContextHandler:781 - Started o.s.j.s.ServletContextHandler@1ebbdcb2{/executors,null,AVAILABLE,@Spark}
2019-05-23 09:55:25 INFO  ContextHandler:781 - Started o.s.j.s.ServletContextHandler@7292a773{/executors/json,null,AVAILABLE,@Spark}
2019-05-23 09:55:25 INFO  ContextHandler:781 - Started o.s.j.s.ServletContextHandler@2f097a86{/executors/threadDump,null,AVAILABLE,@Spark}
2019-05-23 09:55:25 INFO  ContextHandler:781 - Started o.s.j.s.ServletContextHandler@65871a00{/executors/threadDump/json,null,AVAILABLE,@Spark}
2019-05-23 09:55:25 INFO  ContextHandler:781 - Started o.s.j.s.ServletContextHandler@2599044e{/static,null,AVAILABLE,@Spark}
2019-05-23 09:55:25 INFO  ContextHandler:781 - Started o.s.j.s.ServletContextHandler@49aafdb9{/,null,AVAILABLE,@Spark}
2019-05-23 09:55:25 INFO  ContextHandler:781 - Started o.s.j.s.ServletContextHandler@6aae65b4{/api,null,AVAILABLE,@Spark}
2019-05-23 09:55:25 INFO  ContextHandler:781 - Started o.s.j.s.ServletContextHandler@74a96e4a{/jobs/job/kill,null,AVAILABLE,@Spark}
2019-05-23 09:55:25 INFO  ContextHandler:781 - Started o.s.j.s.ServletContextHandler@4b8cd1e7{/stages/stage/kill,null,AVAILABLE,@Spark}
2019-05-23 09:55:25 INFO  SparkUI:54 - Bound SparkUI to 0.0.0.0, and started at http://172.23.7.13:4040
2019-05-23 09:55:25 INFO  ExecutorPodsAllocator:54 - Going to request 4 executors from Kubernetes.
2019-05-23 09:55:26 INFO  Utils:54 - Successfully started service 'org.apache.spark.network.netty.NettyBlockTransferService' on port 38819.
2019-05-23 09:55:26 INFO  NettyBlockTransferService:54 - Server created on 172.23.7.13:38819
2019-05-23 09:55:26 INFO  BlockManager:54 - Using org.apache.spark.storage.RandomBlockReplicationPolicy for block replication policy
2019-05-23 09:55:26 INFO  BlockManagerMaster:54 - Registering BlockManager BlockManagerId(driver, 172.23.7.13, 38819, None)
2019-05-23 09:55:26 INFO  BlockManagerMasterEndpoint:54 - Registering block manager 172.23.7.13:38819 with 366.3 MB RAM, BlockManagerId(driver, 172.23.7.13, 38819, None)
2019-05-23 09:55:26 INFO  BlockManagerMaster:54 - Registered BlockManager BlockManagerId(driver, 172.23.7.13, 38819, None)
2019-05-23 09:55:26 INFO  BlockManager:54 - Initialized BlockManager: BlockManagerId(driver, 172.23.7.13, 38819, None)
2019-05-23 09:55:26 INFO  ContextHandler:781 - Started o.s.j.s.ServletContextHandler@4728c648{/metrics/json,null,AVAILABLE,@Spark}
2019-05-23 09:55:32 INFO  KubernetesClusterSchedulerBackend$KubernetesDriverEndpoint:54 - Registered executor NettyRpcEndpointRef(spark-client://Executor) (172.23.7.14:59352) with ID 1
2019-05-23 09:55:32 INFO  BlockManagerMasterEndpoint:54 - Registering block manager 172.23.7.14:44417 with 2.1 GB RAM, BlockManagerId(1, 172.23.7.14, 44417, None)
2019-05-23 09:55:44 INFO  KubernetesClusterSchedulerBackend$KubernetesDriverEndpoint:54 - Registered executor NettyRpcEndpointRef(spark-client://Executor) (172.23.3.13:52178) with ID 4
2019-05-23 09:55:44 INFO  KubernetesClusterSchedulerBackend$KubernetesDriverEndpoint:54 - Registered executor NettyRpcEndpointRef(spark-client://Executor) (172.23.3.12:58960) with ID 3
2019-05-23 09:55:44 INFO  BlockManagerMasterEndpoint:54 - Registering block manager 172.23.3.12:38405 with 2.1 GB RAM, BlockManagerId(3, 172.23.3.12, 38405, None)
2019-05-23 09:55:44 INFO  BlockManagerMasterEndpoint:54 - Registering block manager 172.23.3.13:37415 with 2.1 GB RAM, BlockManagerId(4, 172.23.3.13, 37415, None)
2019-05-23 09:55:55 INFO  KubernetesClusterSchedulerBackend:54 - SchedulerBackend is ready for scheduling beginning after waiting maxRegisteredResourcesWaitingTime: 30000(ms)
2019-05-23 09:55:56 INFO  SharedState:54 - Setting hive.metastore.warehouse.dir ('null') to the value of spark.sql.warehouse.dir ('file:/app/spark-warehouse').
2019-05-23 09:55:56 INFO  SharedState:54 - Warehouse path is 'file:/app/spark-warehouse'.
2019-05-23 09:55:56 INFO  ContextHandler:781 - Started o.s.j.s.ServletContextHandler@39ac10c6{/SQL,null,AVAILABLE,@Spark}
2019-05-23 09:55:56 INFO  ContextHandler:781 - Started o.s.j.s.ServletContextHandler@9e46b6c{/SQL/json,null,AVAILABLE,@Spark}
2019-05-23 09:55:56 INFO  ContextHandler:781 - Started o.s.j.s.ServletContextHandler@3e172341{/SQL/execution,null,AVAILABLE,@Spark}
2019-05-23 09:55:56 INFO  ContextHandler:781 - Started o.s.j.s.ServletContextHandler@2aa8f80d{/SQL/execution/json,null,AVAILABLE,@Spark}
2019-05-23 09:55:56 INFO  ContextHandler:781 - Started o.s.j.s.ServletContextHandler@10db9c1c{/static/sql,null,AVAILABLE,@Spark}
2019-05-23 09:55:56 INFO  StateStoreCoordinatorRef:54 - Registered StateStoreCoordinator endpoint
2019-05-23 09:55:59 INFO  CodeGenerator:54 - Code generated in 232.32833 ms
2019-05-23 09:55:59 INFO  SparkContext:54 - Starting job: toPandas at /app/train.py:55
2019-05-23 09:55:59 INFO  DAGScheduler:54 - Got job 0 (toPandas at /app/train.py:55) with 3 output partitions
2019-05-23 09:55:59 INFO  DAGScheduler:54 - Final stage: ResultStage 0 (toPandas at /app/train.py:55)
2019-05-23 09:55:59 INFO  DAGScheduler:54 - Parents of final stage: List()
2019-05-23 09:55:59 INFO  DAGScheduler:54 - Missing parents: List()
2019-05-23 09:55:59 INFO  DAGScheduler:54 - Submitting ResultStage 0 (MapPartitionsRDD[7] at toPandas at /app/train.py:55), which has no missing parents
2019-05-23 09:55:59 INFO  MemoryStore:54 - Block broadcast_0 stored as values in memory (estimated size 18.4 KB, free 366.3 MB)
2019-05-23 09:55:59 INFO  MemoryStore:54 - Block broadcast_0_piece0 stored as bytes in memory (estimated size 8.4 KB, free 366.3 MB)
2019-05-23 09:55:59 INFO  BlockManagerInfo:54 - Added broadcast_0_piece0 in memory on 172.23.7.13:38819 (size: 8.4 KB, free: 366.3 MB)
2019-05-23 09:55:59 INFO  SparkContext:54 - Created broadcast 0 from broadcast at DAGScheduler.scala:1161
2019-05-23 09:55:59 INFO  DAGScheduler:54 - Submitting 3 missing tasks from ResultStage 0 (MapPartitionsRDD[7] at toPandas at /app/train.py:55) (first 15 tasks are for partitions Vector(0, 1, 2))
2019-05-23 09:55:59 INFO  TaskSchedulerImpl:54 - Adding task set 0.0 with 3 tasks
2019-05-23 09:55:59 WARN  TaskSetManager:66 - Stage 0 contains a task of very large size (164 KB). The maximum recommended task size is 100 KB.
2019-05-23 09:55:59 INFO  TaskSetManager:54 - Starting task 0.0 in stage 0.0 (TID 0, 172.23.7.14, executor 1, partition 0, PROCESS_LOCAL, 168121 bytes)
2019-05-23 09:55:59 INFO  TaskSetManager:54 - Starting task 1.0 in stage 0.0 (TID 1, 172.23.3.13, executor 4, partition 1, PROCESS_LOCAL, 329259 bytes)
2019-05-23 09:55:59 INFO  TaskSetManager:54 - Starting task 2.0 in stage 0.0 (TID 2, 172.23.3.12, executor 3, partition 2, PROCESS_LOCAL, 295921 bytes)
2019-05-23 09:56:00 INFO  BlockManagerInfo:54 - Added broadcast_0_piece0 in memory on 172.23.7.14:44417 (size: 8.4 KB, free: 2.1 GB)
2019-05-23 09:56:00 INFO  BlockManagerInfo:54 - Added broadcast_0_piece0 in memory on 172.23.3.12:38405 (size: 8.4 KB, free: 2.1 GB)
2019-05-23 09:56:00 INFO  BlockManagerInfo:54 - Added broadcast_0_piece0 in memory on 172.23.3.13:37415 (size: 8.4 KB, free: 2.1 GB)
2019-05-23 09:56:01 INFO  TaskSetManager:54 - Finished task 0.0 in stage 0.0 (TID 0) in 2090 ms on 172.23.7.14 (executor 1) (1/3)
2019-05-23 09:56:01 INFO  PythonAccumulatorV2:54 - Connected to AccumulatorServer at host: 127.0.0.1 port: 36045
2019-05-23 09:56:02 INFO  TaskSetManager:54 - Finished task 1.0 in stage 0.0 (TID 1) in 2749 ms on 172.23.3.13 (executor 4) (2/3)
2019-05-23 09:56:02 INFO  TaskSetManager:54 - Finished task 2.0 in stage 0.0 (TID 2) in 2864 ms on 172.23.3.12 (executor 3) (3/3)
2019-05-23 09:56:02 INFO  TaskSchedulerImpl:54 - Removed TaskSet 0.0, whose tasks have all completed, from pool 
2019-05-23 09:56:02 INFO  DAGScheduler:54 - ResultStage 0 (toPandas at /app/train.py:55) finished in 3.072 s
2019-05-23 09:56:02 INFO  DAGScheduler:54 - Job 0 finished: toPandas at /app/train.py:55, took 3.140069 s
2019-05-23 09:56:02 INFO  ContextCleaner:54 - Cleaned accumulator 28
2019-05-23 09:56:02 INFO  ContextCleaner:54 - Cleaned accumulator 30
2019-05-23 09:56:02 INFO  ContextCleaner:54 - Cleaned accumulator 18
2019-05-23 09:56:02 INFO  ContextCleaner:54 - Cleaned accumulator 17
2019-05-23 09:56:02 INFO  ContextCleaner:54 - Cleaned accumulator 31
2019-05-23 09:56:02 INFO  ContextCleaner:54 - Cleaned accumulator 15
2019-05-23 09:56:02 INFO  ContextCleaner:54 - Cleaned accumulator 22
2019-05-23 09:56:03 INFO  BlockManagerInfo:54 - Removed broadcast_0_piece0 on 172.23.7.13:38819 in memory (size: 8.4 KB, free: 366.3 MB)
2019-05-23 09:56:03 INFO  CodeGenerator:54 - Code generated in 28.683276 ms
2019-05-23 09:56:03 INFO  BlockManagerInfo:54 - Removed broadcast_0_piece0 on 172.23.3.13:37415 in memory (size: 8.4 KB, free: 2.1 GB)
2019-05-23 09:56:03 INFO  BlockManagerInfo:54 - Removed broadcast_0_piece0 on 172.23.7.14:44417 in memory (size: 8.4 KB, free: 2.1 GB)
2019-05-23 09:56:03 INFO  SparkContext:54 - Starting job: toPandas at /app/train.py:56
2019-05-23 09:56:03 INFO  BlockManagerInfo:54 - Removed broadcast_0_piece0 on 172.23.3.12:38405 in memory (size: 8.4 KB, free: 2.1 GB)
2019-05-23 09:56:03 INFO  DAGScheduler:54 - Got job 1 (toPandas at /app/train.py:56) with 3 output partitions
2019-05-23 09:56:03 INFO  DAGScheduler:54 - Final stage: ResultStage 1 (toPandas at /app/train.py:56)
2019-05-23 09:56:03 INFO  DAGScheduler:54 - Parents of final stage: List()
2019-05-23 09:56:03 INFO  DAGScheduler:54 - Missing parents: List()
2019-05-23 09:56:03 INFO  DAGScheduler:54 - Submitting ResultStage 1 (MapPartitionsRDD[10] at toPandas at /app/train.py:56), which has no missing parents
2019-05-23 09:56:03 INFO  MemoryStore:54 - Block broadcast_1 stored as values in memory (estimated size 18.4 KB, free 366.3 MB)
2019-05-23 09:56:03 INFO  MemoryStore:54 - Block broadcast_1_piece0 stored as bytes in memory (estimated size 8.4 KB, free 366.3 MB)
2019-05-23 09:56:03 INFO  BlockManagerInfo:54 - Added broadcast_1_piece0 in memory on 172.23.7.13:38819 (size: 8.4 KB, free: 366.3 MB)
2019-05-23 09:56:03 INFO  SparkContext:54 - Created broadcast 1 from broadcast at DAGScheduler.scala:1161
2019-05-23 09:56:03 INFO  DAGScheduler:54 - Submitting 3 missing tasks from ResultStage 1 (MapPartitionsRDD[10] at toPandas at /app/train.py:56) (first 15 tasks are for partitions Vector(0, 1, 2))
2019-05-23 09:56:03 INFO  TaskSchedulerImpl:54 - Adding task set 1.0 with 3 tasks
2019-05-23 09:56:03 WARN  TaskSetManager:66 - Stage 1 contains a task of very large size (164 KB). The maximum recommended task size is 100 KB.
2019-05-23 09:56:03 INFO  TaskSetManager:54 - Starting task 0.0 in stage 1.0 (TID 3, 172.23.3.12, executor 3, partition 0, PROCESS_LOCAL, 168121 bytes)
2019-05-23 09:56:03 INFO  TaskSetManager:54 - Starting task 1.0 in stage 1.0 (TID 4, 172.23.7.14, executor 1, partition 1, PROCESS_LOCAL, 329259 bytes)
2019-05-23 09:56:03 INFO  TaskSetManager:54 - Starting task 2.0 in stage 1.0 (TID 5, 172.23.3.13, executor 4, partition 2, PROCESS_LOCAL, 295921 bytes)
2019-05-23 09:56:03 INFO  ContextCleaner:54 - Cleaned accumulator 25
2019-05-23 09:56:03 INFO  ContextCleaner:54 - Cleaned accumulator 20
2019-05-23 09:56:03 INFO  ContextCleaner:54 - Cleaned accumulator 21
2019-05-23 09:56:03 INFO  ContextCleaner:54 - Cleaned accumulator 11
2019-05-23 09:56:03 INFO  ContextCleaner:54 - Cleaned accumulator 26
2019-05-23 09:56:03 INFO  ContextCleaner:54 - Cleaned accumulator 16
2019-05-23 09:56:03 INFO  ContextCleaner:54 - Cleaned accumulator 27
2019-05-23 09:56:03 INFO  ContextCleaner:54 - Cleaned accumulator 10
2019-05-23 09:56:03 INFO  ContextCleaner:54 - Cleaned accumulator 12
2019-05-23 09:56:03 INFO  ContextCleaner:54 - Cleaned accumulator 13
2019-05-23 09:56:03 INFO  ContextCleaner:54 - Cleaned accumulator 29
2019-05-23 09:56:03 INFO  ContextCleaner:54 - Cleaned accumulator 14
2019-05-23 09:56:03 INFO  ContextCleaner:54 - Cleaned accumulator 19
2019-05-23 09:56:03 INFO  ContextCleaner:54 - Cleaned accumulator 23
2019-05-23 09:56:03 INFO  ContextCleaner:54 - Cleaned accumulator 24
2019-05-23 09:56:03 INFO  ContextCleaner:54 - Cleaned accumulator 7
2019-05-23 09:56:03 INFO  ContextCleaner:54 - Cleaned accumulator 9
2019-05-23 09:56:03 INFO  ContextCleaner:54 - Cleaned accumulator 8
2019-05-23 09:56:03 INFO  BlockManagerInfo:54 - Added broadcast_1_piece0 in memory on 172.23.7.14:44417 (size: 8.4 KB, free: 2.1 GB)
2019-05-23 09:56:03 INFO  BlockManagerInfo:54 - Added broadcast_1_piece0 in memory on 172.23.3.12:38405 (size: 8.4 KB, free: 2.1 GB)
2019-05-23 09:56:03 INFO  BlockManagerInfo:54 - Added broadcast_1_piece0 in memory on 172.23.3.13:37415 (size: 8.4 KB, free: 2.1 GB)
2019-05-23 09:56:03 INFO  TaskSetManager:54 - Finished task 1.0 in stage 1.0 (TID 4) in 183 ms on 172.23.7.14 (executor 1) (1/3)
2019-05-23 09:56:03 INFO  TaskSetManager:54 - Finished task 0.0 in stage 1.0 (TID 3) in 209 ms on 172.23.3.12 (executor 3) (2/3)
2019-05-23 09:56:03 INFO  TaskSetManager:54 - Finished task 2.0 in stage 1.0 (TID 5) in 216 ms on 172.23.3.13 (executor 4) (3/3)
2019-05-23 09:56:03 INFO  TaskSchedulerImpl:54 - Removed TaskSet 1.0, whose tasks have all completed, from pool 
2019-05-23 09:56:03 INFO  DAGScheduler:54 - ResultStage 1 (toPandas at /app/train.py:56) finished in 0.231 s
2019-05-23 09:56:03 INFO  DAGScheduler:54 - Job 1 finished: toPandas at /app/train.py:56, took 0.239941 s
2019-05-23 09:56:03,321 INFO  __main__ - Elasticnet model (alpha=0.500000, l1_ratio=0.500000):
2019-05-23 09:56:03,322 INFO  __main__ -   RMSE: 0.8100720438875602
2019-05-23 09:56:03,322 INFO  __main__ -   MAE: 0.6155234819759956
2019-05-23 09:56:03,322 INFO  __main__ -   R2: 0.13873085582333244
2019-05-23 09:56:03,452 INFO  __main__ - Response: status_code=202, data={'entity_id': '5b9aa99e-2f2d-4e77-971c-3d35178a8c01', 'created_at': 'Thu, 23 May 2019 09:54:48 GMT', 'updated_at': 'Thu, 23 May 2019 09:54:48 GMT', 'pipeline': {'entity_id': '866d9dd4-5661-4b5f-bdbe-cb2d3bd5e940', 'public_id': 'we-will-wine-with-winning-wine-3a28cfa0', 'created_at': 'Thu, 23 May 2019 09:53:33 GMT', 'updated_at': 'Thu, 23 May 2019 09:53:33 GMT', 'pipeline_name': 'We will wine with winning wine 🍷!', 'pipeline_source': {'commit': '918983a0f24ae6e96b347f82abd75b0f15ae5eb7', 'ref': 'master', 'uri': 'https://github.com/basisai/span-example.git'}, 'default_script_parameters': {'ALPHA': '0.5', 'L1_RATIO': '0.5'}, 'secret_names': ['DUMMY_SECRET_A', 'DUMMY_SECRET_B']}, 'script_parameters': {'ALPHA': '0.5', 'L1_RATIO': '0.5'}, 'metrics': {'RMSE': 0.8100720438875602}, 'resources': {'cpu': '2', 'memory': '4G', 'ephemeral_storage': '8G'}, 'status': 'Queued', 'environment': {'entity_id': 'b38d535f-f22d-4521-a103-d71549b44cf4', 'public_id': 'canary-dev', 'training_context_id': 'canary-dev-training', 'deployment_context_id': 'canary-dev-deployment', 'created_at': 'Thu, 23 May 2019 06:32:22 GMT', 'updated_at': 'Thu, 23 May 2019 06:32:22 GMT'}, 'run_source_commit': '6df97d3bc07be3eaad67ea9ee241c51753d30ab1', 'run_source': {'commit': '6df97d3bc07be3eaad67ea9ee241c51753d30ab1', 'ref': 'master', 'uri': 'https://github.com/basisai/span-example.git'}}
2019-05-23 09:56:03,562 INFO  __main__ - Response: status_code=202, data={'entity_id': '5b9aa99e-2f2d-4e77-971c-3d35178a8c01', 'created_at': 'Thu, 23 May 2019 09:54:48 GMT', 'updated_at': 'Thu, 23 May 2019 09:54:48 GMT', 'pipeline': {'entity_id': '866d9dd4-5661-4b5f-bdbe-cb2d3bd5e940', 'public_id': 'we-will-wine-with-winning-wine-3a28cfa0', 'created_at': 'Thu, 23 May 2019 09:53:33 GMT', 'updated_at': 'Thu, 23 May 2019 09:53:33 GMT', 'pipeline_name': 'We will wine with winning wine 🍷!', 'pipeline_source': {'commit': '918983a0f24ae6e96b347f82abd75b0f15ae5eb7', 'ref': 'master', 'uri': 'https://github.com/basisai/span-example.git'}, 'default_script_parameters': {'ALPHA': '0.5', 'L1_RATIO': '0.5'}, 'secret_names': ['DUMMY_SECRET_A', 'DUMMY_SECRET_B']}, 'script_parameters': {'ALPHA': '0.5', 'L1_RATIO': '0.5'}, 'metrics': {'MAE': 0.6155234819759956, 'RMSE': 0.8100720438875602}, 'resources': {'cpu': '2', 'memory': '4G', 'ephemeral_storage': '8G'}, 'status': 'Queued', 'environment': {'entity_id': 'b38d535f-f22d-4521-a103-d71549b44cf4', 'public_id': 'canary-dev', 'training_context_id': 'canary-dev-training', 'deployment_context_id': 'canary-dev-deployment', 'created_at': 'Thu, 23 May 2019 06:32:22 GMT', 'updated_at': 'Thu, 23 May 2019 06:32:22 GMT'}, 'run_source_commit': '6df97d3bc07be3eaad67ea9ee241c51753d30ab1', 'run_source': {'commit': '6df97d3bc07be3eaad67ea9ee241c51753d30ab1', 'ref': 'master', 'uri': 'https://github.com/basisai/span-example.git'}}
2019-05-23 09:56:03,707 INFO  __main__ - Response: status_code=202, data={'entity_id': '5b9aa99e-2f2d-4e77-971c-3d35178a8c01', 'created_at': 'Thu, 23 May 2019 09:54:48 GMT', 'updated_at': 'Thu, 23 May 2019 09:54:48 GMT', 'pipeline': {'entity_id': '866d9dd4-5661-4b5f-bdbe-cb2d3bd5e940', 'public_id': 'we-will-wine-with-winning-wine-3a28cfa0', 'created_at': 'Thu, 23 May 2019 09:53:33 GMT', 'updated_at': 'Thu, 23 May 2019 09:53:33 GMT', 'pipeline_name': 'We will wine with winning wine 🍷!', 'pipeline_source': {'commit': '918983a0f24ae6e96b347f82abd75b0f15ae5eb7', 'ref': 'master', 'uri': 'https://github.com/basisai/span-example.git'}, 'default_script_parameters': {'ALPHA': '0.5', 'L1_RATIO': '0.5'}, 'secret_names': ['DUMMY_SECRET_A', 'DUMMY_SECRET_B']}, 'script_parameters': {'ALPHA': '0.5', 'L1_RATIO': '0.5'}, 'metrics': {'R2': 0.13873085582333244, 'MAE': 0.6155234819759956, 'RMSE': 0.8100720438875602}, 'resources': {'cpu': '2', 'memory': '4G', 'ephemeral_storage': '8G'}, 'status': 'Queued', 'environment': {'entity_id': 'b38d535f-f22d-4521-a103-d71549b44cf4', 'public_id': 'canary-dev', 'training_context_id': 'canary-dev-training', 'deployment_context_id': 'canary-dev-deployment', 'created_at': 'Thu, 23 May 2019 06:32:22 GMT', 'updated_at': 'Thu, 23 May 2019 06:32:22 GMT'}, 'run_source_commit': '6df97d3bc07be3eaad67ea9ee241c51753d30ab1', 'run_source': {'commit': '6df97d3bc07be3eaad67ea9ee241c51753d30ab1', 'ref': 'master', 'uri': 'https://github.com/basisai/span-example.git'}}
2019-05-23 09:56:03 INFO  KubernetesClusterSchedulerBackend$KubernetesDriverEndpoint:54 - Registered executor NettyRpcEndpointRef(spark-client://Executor) (172.23.1.10:47612) with ID 2
2019-05-23 09:56:03,858 INFO  __main__ - Response: status_code=202, data={'entity_id': '5b9aa99e-2f2d-4e77-971c-3d35178a8c01', 'created_at': 'Thu, 23 May 2019 09:54:48 GMT', 'updated_at': 'Thu, 23 May 2019 09:54:48 GMT', 'pipeline': {'entity_id': '866d9dd4-5661-4b5f-bdbe-cb2d3bd5e940', 'public_id': 'we-will-wine-with-winning-wine-3a28cfa0', 'created_at': 'Thu, 23 May 2019 09:53:33 GMT', 'updated_at': 'Thu, 23 May 2019 09:53:33 GMT', 'pipeline_name': 'We will wine with winning wine 🍷!', 'pipeline_source': {'commit': '918983a0f24ae6e96b347f82abd75b0f15ae5eb7', 'ref': 'master', 'uri': 'https://github.com/basisai/span-example.git'}, 'default_script_parameters': {'ALPHA': '0.5', 'L1_RATIO': '0.5'}, 'secret_names': ['DUMMY_SECRET_A', 'DUMMY_SECRET_B']}, 'script_parameters': {'ALPHA': '0.5', 'L1_RATIO': '0.5'}, 'metrics': {'R2': 0.13873085582333244, 'MAE': 0.6155234819759956, 'RMSE': 0.8100720438875602, 'binary_classifier_chart': [{'fn': 0, 'fp': 978, 'tn': 0, 'tp': 255, 'threshold': 0.0}, {'fn': 0, 'fp': 978, 'tn': 0, 'tp': 255, 'threshold': 0.05}, {'fn': 0, 'fp': 978, 'tn': 0, 'tp': 255, 'threshold': 0.1}, {'fn': 0, 'fp': 978, 'tn': 0, 'tp': 255, 'threshold': 0.15000000000000002}, {'fn': 0, 'fp': 978, 'tn': 0, 'tp': 255, 'threshold': 0.2}, {'fn': 0, 'fp': 978, 'tn': 0, 'tp': 255, 'threshold': 0.25}, {'fn': 0, 'fp': 978, 'tn': 0, 'tp': 255, 'threshold': 0.30000000000000004}, {'fn': 0, 'fp': 978, 'tn': 0, 'tp': 255, 'threshold': 0.35000000000000003}, {'fn': 0, 'fp': 978, 'tn': 0, 'tp': 255, 'threshold': 0.4}, {'fn': 0, 'fp': 978, 'tn': 0, 'tp': 255, 'threshold': 0.45}, {'fn': 0, 'fp': 978, 'tn': 0, 'tp': 255, 'threshold': 0.5}, {'fn': 5, 'fp': 950, 'tn': 28, 'tp': 250, 'threshold': 0.55}, {'fn': 97, 'fp': 220, 'tn': 758, 'tp': 158, 'threshold': 0.6000000000000001}, {'fn': 255, 'fp': 0, 'tn': 978, 'tp': 0, 'threshold': 0.65}, {'fn': 255, 'fp': 0, 'tn': 978, 'tp': 0, 'threshold': 0.7000000000000001}, {'fn': 255, 'fp': 0, 'tn': 978, 'tp': 0, 'threshold': 0.75}, {'fn': 255, 'fp': 0, 'tn': 978, 'tp': 0, 'threshold': 0.8}, {'fn': 255, 'fp': 0, 'tn': 978, 'tp': 0, 'threshold': 0.8500000000000001}, {'fn': 255, 'fp': 0, 'tn': 978, 'tp': 0, 'threshold': 0.9}, {'fn': 255, 'fp': 0, 'tn': 978, 'tp': 0, 'threshold': 0.9500000000000001}]}, 'resources': {'cpu': '2', 'memory': '4G', 'ephemeral_storage': '8G'}, 'status': 'Queued', 'environment': {'entity_id': 'b38d535f-f22d-4521-a103-d71549b44cf4', 'public_id': 'canary-dev', 'training_context_id': 'canary-dev-training', 'deployment_context_id': 'canary-dev-deployment', 'created_at': 'Thu, 23 May 2019 06:32:22 GMT', 'updated_at': 'Thu, 23 May 2019 06:32:22 GMT'}, 'run_source_commit': '6df97d3bc07be3eaad67ea9ee241c51753d30ab1', 'run_source': {'commit': '6df97d3bc07be3eaad67ea9ee241c51753d30ab1', 'ref': 'master', 'uri': 'https://github.com/basisai/span-example.git'}}
2019-05-23 09:56:03 INFO  BlockManagerMasterEndpoint:54 - Registering block manager 172.23.1.10:40403 with 2.1 GB RAM, BlockManagerId(2, 172.23.1.10, 40403, None)
2019-05-23 09:56:04 INFO  SparkContext:54 - Invoking stop() from shutdown hook
2019-05-23 09:56:04 INFO  AbstractConnector:318 - Stopped Spark@6dc312a{HTTP/1.1,[http/1.1]}{0.0.0.0:4040}
2019-05-23 09:56:04 INFO  SparkUI:54 - Stopped Spark web UI at http://172.23.7.13:4040
2019-05-23 09:56:04 INFO  KubernetesClusterSchedulerBackend:54 - Shutting down all executors
2019-05-23 09:56:04 INFO  KubernetesClusterSchedulerBackend$KubernetesDriverEndpoint:54 - Asking each executor to shut down
2019-05-23 09:56:04 WARN  ExecutorPodsWatchSnapshotSource:87 - Kubernetes client has been closed (this is expected if the application is shutting down.)
2019-05-23 09:56:04 INFO  MapOutputTrackerMasterEndpoint:54 - MapOutputTrackerMasterEndpoint stopped!
2019-05-23 09:56:04 INFO  MemoryStore:54 - MemoryStore cleared
2019-05-23 09:56:04 INFO  BlockManager:54 - BlockManager stopped
2019-05-23 09:56:04 INFO  BlockManagerMaster:54 - BlockManagerMaster stopped
2019-05-23 09:56:04 INFO  OutputCommitCoordinator$OutputCommitCoordinatorEndpoint:54 - OutputCommitCoordinator stopped!
2019-05-23 09:56:04 INFO  SparkContext:54 - Successfully stopped SparkContext
2019-05-23 09:56:04 INFO  ShutdownHookManager:54 - Shutdown hook called
2019-05-23 09:56:04 INFO  ShutdownHookManager:54 - Deleting directory /tmp/spark-88e91a54-4858-4ab6-b689-b366f1fe9ea0
2019-05-23 09:56:04 INFO  ShutdownHookManager:54 - Deleting directory /tmp/spark-04754686-5067-4a28-b72a-7a49689f2571/pyspark-a6c63be7-9072-488c-892b-b312d7892b50
2019-05-23 09:56:04 INFO  ShutdownHookManager:54 - Deleting directory /tmp/spark-04754686-5067-4a28-b72a-7a49689f2571

[BDRK] Log stream closed
```
</p>
</details>


# Feature Pipelines

## Create
You can create a training pipeline from a private git repository using `POST /v1/feature_pipeline`

```
curl -X POST \
  https://api.bdrk.ai/v1/feature_pipeline/ \
  -H 'Authorization: Bearer *********' \
  -H 'Content-Type: application/json' \
  -H 'cache-control: no-cache' \
  -d '{
	"name": "We will wine with winning wine 🍷!",
	"uri": "https://github.com/basisai/span-example.git",
	"ref": "master",
	"username": "*********",
	"password": "*********"
  }'
```

<details><summary>Response</summary>
<p>

```
{
    "pipeline_id": "19ff557d-3cac-41bc-bfdc-593e7e8e09fd",
    "public_id": "we-will-wine-with-winning-wine-e537246d",
    "created_at": "Tue, 14 May 2019 03:19:51 GMT",
    "updated_at": "Tue, 14 May 2019 03:19:51 GMT",
    "pipeline_name": "We will wine with winning wine 🍷!",
    "pipeline_source": {
        "commit": "c3a042deb7285ad40665770f4951fcf8fde91046",
        "ref": "master",
        "uri": "https://github.com/basisai/span-example.git"
    },
    "default_script_parameters": {
        "EMBEDDING_PATH": "gs://my-bucket/embedding.txt",
        "DUMMY_PARAMETER": "0.5"
    },
    "secret_names": [
        "DUMMY_SECRET_C",
        "DUMMY_SECRET_D"
    ],
    "features": [
        {
            "key": "user_id",
            "name": "power_user",
            "description": "whether user is user_id"
        },
        {
            "key": "product_id",
            "name": "cross_border_product",
            "description": "whether the product is cross-border"
        }

}
```
</p>
</details>

## Run
After creating a feature pipeline, user can create a run for a specific feature pipeline using `GET /v1/feature_pipeline/{pipeline_public_id}/run`. To run a pipeline, you need to have been assigned an `environment_public_id`. You can get the list of associated environments as shown in the tutorial earlier using `GET /v1/environment` 

```
curl -X POST \
   https://api.bdrk.ai/v1/feature_pipeline/we-will-wine-with-winning-wine-e537246d/run/ \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer *********' \
  -H 'Cache-Control: no-cache' \
  -H 'Connection: keep-alive' \
  -H 'Content-Type: application/json' \
  -d '{
	"environment_public_id": "your-environment"
  }'
```

<details><summary>Response</summary>
<p>

```
{
    "run_id": "b29a6232-2868-4e9f-8142-eb6bec4b8808",
    "created_at": "Tue, 14 May 2019 03:25:48 GMT",
    "updated_at": "Tue, 14 May 2019 03:25:48 GMT",
    "pipeline": {
        "pipeline_id": "19ff557d-3cac-41bc-bfdc-593e7e8e09fd",
        "public_id": "we-will-wine-with-winning-wine-e537246d",
        "created_at": "Tue, 14 May 2019 03:19:51 GMT",
        "updated_at": "Tue, 14 May 2019 03:19:51 GMT",
        "pipeline_name": "We will wine with winning wine 🍷!",
        "pipeline_source": {
            "commit": "c3a042deb7285ad40665770f4951fcf8fde91046",
            "ref": "master",
            "uri": "https://github.com/basisai/span-example.git"
        },
        "default_script_parameters": {
        "EMBEDDING_PATH": "gs://my-bucket/embeddings.txt",
            "DUMMY_PARAMETER": "0.5"
        },
        "secret_names": [
            "DUMMY_SECRET_C",
            "DUMMY_SECRET_D"
        ]
    },
    "script_parameters": {
        "EMBEDDING_PATH": "gs://my-bucket/my-other-embeddings.txt",
        "DUMMY_PARAMETER": "0.5"
    },
    "metrics": {},
    "resources": {
        "cpu": "2",
        "memory": "4G",
        "ephemeral_storage": "8G"
    },
    "status": "Accepted",
    "environment": {
        "environment_id": "8096071f-7bb5-4bc1-a3bb-89a9c30bfebf",
        "public_id": "your-environment",
        "training_context_id": "your-environment-training",
        "deployment_context_id": "your-environment-deployment",
        "created_at": "Tue, 14 May 2019 02:19:09 GMT",
        "updated_at": "Tue, 14 May 2019 02:19:09 GMT"
    },
    "run_source_commit": "c3a042deb7285ad40665770f4951fcf8fde91046"
}
```
</p>
</details>


You can get information about the feature pipeline run, including its status using `GET /v1/feature_pipeline_run/{run_id}`

```
curl -X GET \
   https://api.bdrk.ai/v1/feature_pipeline_run/b29a6232-2868-4e9f-8142-eb6bec4b8808 \
  -H 'Authorization: Bearer ****' \
  -H 'Content-Type: application/json'
```

<details><summary>Response</summary>
<p>

```
{
    "run_id": "b29a6232-2868-4e9f-8142-eb6bec4b8808",
    "created_at": "Tue, 14 May 2019 03:25:48 GMT",
    "updated_at": "Tue, 14 May 2019 03:25:48 GMT",
    "pipeline": {
        "pipeline_id": "19ff557d-3cac-41bc-bfdc-593e7e8e09fd",
        "public_id": "we-will-wine-with-winning-wine-e537246d",
        "created_at": "Tue, 14 May 2019 03:19:51 GMT",
        "updated_at": "Tue, 14 May 2019 03:19:51 GMT",
        "pipeline_name": "We will wine with winning wine 🍷!",
        "pipeline_source": {
            "commit": "c3a042deb7285ad40665770f4951fcf8fde91046",
            "ref": "master",
            "uri": "https://github.com/basisai/span-example.git"
        },
        "default_script_parameters": {
            "EMBEDDING_PATH": "gs://my-bucket/embeddings.txt",
            "DUMMY_PARAMETER": "0.5"
        },
        "secret_names": [
            "DUMMY_SECRET_C",
            "DUMMY_SECRET_D"
        ]
    },
    "script_parameters": {
            "EMBEDDING_PATH": "gs://my-bucket/my-other-embeddings.txt",
        "DUMMY_PARAMETER": "0.5"
    },
    "metrics": {},
    "resources": {
        "cpu": "2",
        "memory": "4G",
        "ephemeral_storage": "8G"
    },
    "status": "Queued",
    "environment": {
        "environment_id": "8096071f-7bb5-4bc1-a3bb-89a9c30bfebf",
        "public_id": "your-environment",
        "training_context_id": "your-environment-training",
        "deployment_context_id": "your-environment-deployment",
        "created_at": "Tue, 14 May 2019 02:19:09 GMT",
        "updated_at": "Tue, 14 May 2019 02:19:09 GMT"
    },
    "run_source_commit": "c3a042deb7285ad40665770f4951fcf8fde91046"
}
```
</p>
</details>
