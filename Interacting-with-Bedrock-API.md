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

You can create a training pipeline from a private git repository using `POST /v1/training_pipeline`

```
curl -X POST \
  https://api.bdrk.ai/v1/training_pipeline/ \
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

Now you can use create a training pipeline run using `POST /v1/training_pipeline/{pipeline_public_id}/run`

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

You can get information about the training pipeline run, including its status using `GET /v1/training_run/{run_id}`

```
curl -X GET \
   https://api.bdrk.ai/v1/training_run/7ae126fb-7416-4953-9d90-234f241f9d94 \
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

## Get all pipeline runs

You can get the training pipeline run ids for a specific training pipeline using `GET /v1/training_pipeline/{pipeline_public_id}/run`

```
curl -X GET \
  https://api.bdrk.ai/v1/training_pipeline/test-pipeline-1234-8f9f2302/run/ \
  -H 'Authorization: Bearer *********' \
  -H 'Cache-Control: no-cache' \
```

<details><summary>Response</summary>
<p>

```
[
    {
        "entity_id": "ff9ac6c2-c629-440a-9be0-659425cafbb7",
        "created_at": "Mon, 08 Jul 2019 09:29:02 GMT",
        "updated_at": "Mon, 08 Jul 2019 09:29:02 GMT",
        "pipeline": {
            "entity_id": "e96e7b51-a581-4423-9189-89e5abbe6713",
            "public_id": "test-pipeline-1234-8f9f2302",
            "created_at": "Mon, 08 Jul 2019 09:28:50 GMT",
            "updated_at": "Mon, 08 Jul 2019 09:28:50 GMT",
            "pipeline_name": "test-pipeline-1234",
            "pipeline_source": {
                "commit": "ea7e7e44a6ba9493a1a1f0a941d8c66397ae4170",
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
            ],
            "created_by": {
                "entity_id": "bf4b365f-dee8-49f0-8739-0c577fa1f2ec",
                "user_name": "auth0|5d00955130a44a0c63e35bc6",
                "created_at": "Wed, 12 Jun 2019 06:02:38 GMT",
                "updated_at": "Wed, 12 Jun 2019 06:02:38 GMT"
            },
            "config_file_path": "span.hcl"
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
            "cpu": "2000m",
            "memory": "2Gi",
            "ephemeral_storage": "8G"
        },
        "status": "Succeeded",
        "environment": {
            "entity_id": "e810a070-7a7f-429a-9768-39fef8ea49e1",
            "public_id": "playground-production"
        },
        "run_source_commit": "ea7e7e44a6ba9493a1a1f0a941d8c66397ae4170",
        "run_source": {
            "commit": "ea7e7e44a6ba9493a1a1f0a941d8c66397ae4170",
            "ref": "master",
            "uri": "https://github.com/basisai/span-example.git"
        },
        "log_file_name": "ff9ac6c2-c629-440a-9be0-659425cafbb7_log.txt.gz",
        "created_by": {
            "entity_id": "bf4b365f-dee8-49f0-8739-0c577fa1f2ec",
            "user_name": "auth0|5d00955130a44a0c63e35bc6",
            "created_at": "Wed, 12 Jun 2019 06:02:38 GMT",
            "updated_at": "Wed, 12 Jun 2019 06:02:38 GMT"
        },
        "config_file_path": "span.hcl"
    }
]
```
</p>
</details>


## Retrieve logs
You can retrieve logs for a specific training pipeline run using `/v1/training_run/{run_id}/log`

```
curl -X GET \
  https://api.bdrk.ai/v1/training_run/5b9aa99e-2f2d-4e77-971c-3d35178a8c01/log \
  -H 'Authorization: Bearer *********' \
  -H 'Cache-Control: no-cache' \
```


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
After creating a feature pipeline, user can create a run for a specific feature pipeline using `POST /v1/feature_pipeline/{pipeline_public_id}/run`. To run a pipeline, you need to have been assigned an `environment_public_id`. You can get the list of associated environments as shown in the tutorial earlier using `GET /v1/environment` 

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


# Batch scoring pipelines

## Create
Batch scoring pipelines are meant for creating and running batch score jobs. You can create a batch scoring pipeline from a private git repository using `POST /v1/batch_scoring_pipeline/`

```
curl -X POST \
  https://api.bdrk.ai/v1/batch_scoring_pipeline/ \
  -H 'Authorization: Bearer *********' \
  -H 'Content-Type: application/json' \
  -H 'cache-control: no-cache' \
  -d '{
	"name": "We will wine with winning wine 🍷!",
	"uri": "https://github.com/basisai/span-example.git",
	"ref": "master",
	"username": "[GitHub user name]",
	"password": "[Github token]",
	"config_file_path": "span.hcl"
}
```

<details><summary>Response</summary>
<p>

```
{
    "entity_id": "c168e792-5ff0-4dce-84b6-cd0f06cd7b0e",
    "public_id": "we-will-wine-with-winning-wine-db8e72d6",
    "created_at": "Mon, 08 Jul 2019 09:02:44 GMT",
    "updated_at": "Mon, 08 Jul 2019 09:02:44 GMT",
    "pipeline_name": "We will wine with winning wine 🍷!",
    "pipeline_source": {
        "commit": "ea7e7e44a6ba9493a1a1f0a941d8c66397ae4170",
        "ref": "master",
        "uri": "https://github.com/basisai/span-example.git"
    },
    "default_script_parameters": {
        "SOURCE_TABLE": "source_table",
        "TARGET_TABLE": "target_table"
    },
    "secret_names": [
        "DUMMY_SECRET_E",
        "DUMMY_SECRET_F"
    ],
    "created_by": {
        "entity_id": "bf4b365f-dee8-49f0-8739-0c577fa1f2ec",
        "user_name": "auth0|5d00955130a44a0c63e35bc6",
        "created_at": "Wed, 12 Jun 2019 06:02:38 GMT",
        "updated_at": "Wed, 12 Jun 2019 06:02:38 GMT"
    },
    "config_file_path": "span.hcl"
}
```
</p>
</details>

## Run
After creating a batch scoring pipeline, user can create a run for a specific batch scoring pipeline using `POST /v1/batch_scoring_pipeline/{pipeline_public_id}/run`. 

To run a pipeline, you need to have been assigned an `environment_public_id`. You can get the list of associated environments as shown in the tutorial earlier using `GET /v1/environment`. You will also need to provide a training pipeline run id corresponding to the model you want to use for batch scoring job. You can get the training pipeline run ids for a specific training pipeline using `GET /v1/training_pipeline/{pipeline_public_id}/run` as shown in the training pipeline section.

```
curl -X POST \
  https://api.bdrk.ai/v1/batch_scoring_pipeline/we-will-wine-with-winning-wine-db8e72d6/run/ \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer *********' \
  -H 'Cache-Control: no-cache' \
  -H 'Content-Type: application/json' \
  -d '{
	"environment_public_id": "your-environment",
	"training_pipeline_run_id": "your-training-pipeline-run-id"
}'
```
<details><summary>Response</summary>
<p>

```
{
    "entity_id": "f062d853-a113-4d6d-8443-15cbdc269426",
    "created_at": "Mon, 08 Jul 2019 09:39:01 GMT",
    "updated_at": "Mon, 08 Jul 2019 09:39:01 GMT",
    "pipeline": {
        "entity_id": "c168e792-5ff0-4dce-84b6-cd0f06cd7b0e",
        "public_id": "we-will-wine-with-winning-wine-db8e72d6",
        "created_at": "Mon, 08 Jul 2019 09:02:44 GMT",
        "updated_at": "Mon, 08 Jul 2019 09:02:44 GMT",
        "pipeline_name": "We will wine with winning wine 🍷!",
        "pipeline_source": {
            "commit": "ea7e7e44a6ba9493a1a1f0a941d8c66397ae4170",
            "ref": "master",
            "uri": "https://github.com/basisai/span-example.git"
        },
        "default_script_parameters": {
            "SOURCE_TABLE": "source_table",
            "TARGET_TABLE": "target_table"
        },
        "secret_names": [
            "DUMMY_SECRET_E",
            "DUMMY_SECRET_F"
        ],
        "created_by": {
            "entity_id": "bf4b365f-dee8-49f0-8739-0c577fa1f2ec",
            "user_name": "auth0|5d00955130a44a0c63e35bc6",
            "created_at": "Wed, 12 Jun 2019 06:02:38 GMT",
            "updated_at": "Wed, 12 Jun 2019 06:02:38 GMT"
        },
        "config_file_path": "span.hcl"
    },
    "script_parameters": {
        "SOURCE_TABLE": "source_table",
        "TARGET_TABLE": "target_table"
    },
    "metrics": {},
    "resources": {
        "cpu": "2",
        "memory": "4G",
        "ephemeral_storage": "8G"
    },
    "status": "Accepted",
    "environment": {
        "entity_id": "e810a070-7a7f-429a-9768-39fef8ea49e1",
        "public_id": "playground-production"
    },
    "run_source_commit": "ea7e7e44a6ba9493a1a1f0a941d8c66397ae4170",
    "run_source": {
        "commit": "ea7e7e44a6ba9493a1a1f0a941d8c66397ae4170",
        "ref": "master",
        "uri": "https://github.com/basisai/span-example.git"
    },
    "log_file_name": "f062d853-a113-4d6d-8443-15cbdc269426_log.txt.gz",
    "created_by": {
        "entity_id": "bf4b365f-dee8-49f0-8739-0c577fa1f2ec",
        "user_name": "auth0|5d00955130a44a0c63e35bc6",
        "created_at": "Wed, 12 Jun 2019 06:02:38 GMT",
        "updated_at": "Wed, 12 Jun 2019 06:02:38 GMT"
    },
    "config_file_path": "span.hcl",
    "training_pipeline_run_id": "ff9ac6c2-c629-440a-9be0-659425cafbb7"
}
```
</p>
</details>

## Retrieve logs
You can retrieve logs for a specific feature pipeline run using `/v1/feature_pipeline_run/{run_id}/log`

```
curl -X GET \
  https://api.bdrk.ai/v1/feature_pipeline_run/701b01b0-ab9c-4884-9f3b-e41689524332/log \
  -H 'Authorization: Bearer *********' \
  -H 'Cache-Control: no-cache' \
```

## Retrieve artefact

You can retrieve artefact for a particular run using `/v1/artefact/{run_id}`

```
curl -L -X GET \
  https://api.bdrk.ai/v1/artefact/0496ff89-0951-4379-9e1e-edce6fbc868c \
  -H 'Authorization: Bearer *********' \
  -H 'Host: api.bdrk.ai' \
  -H 'cache-control: no-cache' \
  -o 'model.zip'
```

Then you can run

```
unzip model.zip
```

To get back the exact file(s) compressed inside.