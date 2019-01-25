# 1. Train model

API url: https://aa1fvz2tf6.execute-api.us-east-1.amazonaws.com/create_training_job

Header:

````
x-api-key: 001qNZjAhL6NtGS...
````

Body:

````
{  
   "callback_url":{  
      "url":"https://api.chappie.app/v1/ml/train/callback",
      "headers":{  
         "x-api-key":"RPTSPXnpKE3Ri9hPRAyjK1iR7ppAZqwx2bB7sZCz"
      }
   },
   "dataset_endpoint":{  
      "type":"fetch",
      "model":"text_classifier",
      "url":"https://api.chappie.app/v1/ml/datasets/fetch",
      "headers":{  
         "x-api-key":"J3r992TAWcwtpakgljxShdYR73u8LV7ooFRrokMd"
      },
      "pagination":{  
         "begin_offset":0,
         "page_size":200,
         "max_pages":2000
      }
   },
   "training_model":{  
      "image":"065056466896.dkr.ecr.us-east-1.amazonaws.com/text_classifier:latest",
      "hyperparameters":{  
         "job.name":"lambda-sklearn-job-07",
         "max_leaf_nodes":"30",
         "page_size":"100",
         "test_size":"0.1"
      },
      "resource":{  
         "InstanceType":"ml.p2.xlarge",
         "InstanceCount":1,
         "VolumeSizeInGB":5
      }
   },
   "task_def":"ml_tagger",
   "creator":"thaiph"
}
````

Response example:

````
{
    "status": "success",
    "job_name": "sage-maker-train-20190125-090328"
}
````

Sau khi model train thành công, sẽ có trigger gọi callback_url, trả về dữ liệu dạng:

````
{  
   'status':'Completed',
   'logs':'N/A',
   'creator':'thaiph',
   'CreationTime':'2019-01-25 09:03:34',
   'task_def':'ml_tagger',
   'TrainingEndTime':'2019-01-25 09:06:58',
   'model':'https://..../model.tar.gz',
   'job_name':'sage-maker-train-20190125-090328'
}
````

Trong đó `model` là link download model, link này sẽ tồn tại trong 7 ngày, cần download model về và upload lên S3, cung cấp làm input cho việc tạo predict endpoint.

# 2. Serve Model

API create predict endpoint: https://aba35xe1hk.execute-api.us-east-1.amazonaws.com/v1/create-endpoint

Body:

````
{
  "model_name": "text-classifier",
  "docker_image": "065056466896.dkr.ecr.us-east-1.amazonaws.com/text_classifier:latest",
  "dump_model": {
		"type": "s3",
		"uri": "s3://..../text-classifier/model.tar.gz",
		"access_key": "AKIAIYHHB75...",
		"secret_key": "ih6RcUmrwrsnRiX7...."
		},
  "instance_type": "ml.t2.medium"
}
````

Response example:

````
{
    "status": "200",
    "message": "Everything is ok. Endpoint is creating",
    "endpoint_name": "text-classifier20190125-091758"
}
````

Endpoint_name là trường cần thiết để gọi API predict

API predict: https://aba35xe1hk.execute-api.us-east-1.amazonaws.com/v1/predict

Body:
````
{
  "document": "Dita Von Teese là một vũ nữ thoát y, người mẫu, nhà tạo mẫu thời trang, nhà văn và diễn viên nổi tiếng người Mỹ. Cô bắt đầu học múa ba-lê cổ điển từ khi còn rất nhỏ và đã tham gia biển diễn solo từ năm 13 tuổi. Dita tâm sự: \"Khi 15 tuổi, tôi đã rất giỏi, luôn luôn như vậy\". Sau đó, cô vận dụng hoàn hảo những kỹ năng này vào show diễn thoát y và trở nên nổi tiếng khắp thế giới. Không chỉ vậy, nhờ vóc dáng đẹp, Dita Von Teese có những bước tiến nổi bật trong ngành thời trang và được biết đến như một người mẫu cho những bộ nịt eo - corset. Cô sở hữu vòng eo bé tự nhiên kỷ lục 42cm nhờ đeo corset nhiều năm liền. Dita Von Teese còn xuất hiện trên nhiều tạp chí, trong đó phải kể đến Bizarre và Marquis...",
  "endpoint_name":"text-classifier20190125-091758"
}
````

Response example:

````
{
    "body": "[[\"Nhân vật\", 0.331129248468216], [\"Sản phẩm\", 0.2372618346409719], [\"Địa danh\", 0.22275735340428657], [\"Sự kiện\", 0.2088515634865255]]",
    "statusCode": 200
}
````