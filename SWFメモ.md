# SWF概要
## タスク（エグゼキューション）が処理される流れ（SDKレベル）
* SWFにてタスクが処理される流れをSDKレベルのメソッドとSWFのエグゼキューションのステータスのライフサイクルの紐づけで記載
* エグゼキューションは最終的にはrespondDecisionTaskCompletedメソッドにより、「WorkflowExecutionCompleted」となる（エラーが無ければ）
* 「ワーカ」部が利用者にて実装が必要な部分

![swf1](https://user-images.githubusercontent.com/1259315/90605783-c8e9cc00-e239-11ea-96ff-adc1819b2b90.png)

### デサイダの実装例
* ポーリングの結果、1つでも「ActivityTaskCompleted」があれば（アクティビティが実行されていたら）完了する、無ければアクティビティをスケジュールする

![php](https://user-images.githubusercontent.com/1259315/90605884-f0d92f80-e239-11ea-9362-b2376ecbba2b.png)

https://github.com/kuredev/SWF-Sample/blob/master/MySample/decider.php
```php
$result = $client->pollForDecisionTask(array(
    "domain" => "testDomainFromPHP",
    "taskList" => array(
        "name" => "mainTaskList"
    ),
    "identify" => "default",
    "maximumPageSize" => 50,
    "reverseOrder" => true
));
$activity_type_version = "1.0";
$task_token = $result["taskToken"];

//★ポーリングの結果から次のアクションを決定する
if(!isAtivityCompleted($result["events"])){
    $activity_type_name = "testActivity";
    $task_list = "mainTaskList";
    $activity_id = "1";
    $continue_workflow = true;
}else{
    $continue_workflow = false;
}

// Now that we populated our variables based on what we received from SWF, we need to tell SWF what we want to do next
if($continue_workflow === true) {
    $result2 = $client->respondDecisionTaskCompleted(array(
        "taskToken" => $task_token,
        "decisions" => array(
            array(
                "decisionType" => "ScheduleActivityTask",
                "scheduleActivityTaskDecisionAttributes" => array(
                    "activityType" => array(
                        "name" => $activity_type_name,
                        "version" => $activity_type_version
                    ),
                    "taskList" => array(
                        "name" => $task_list
                    ),
                )
            )
        )
    ));
} else if($continue_workflow === false){
    $client->respondDecisionTaskCompleted(array(
        "taskToken" => $task_token,
        "decisions" => array(
            array(
                "decisionType" => "CompleteWorkflowExecution"
            )
        )
    ));
}

function isAtivityCompleted(array $events){
    foreach ($events as $event){
        $eventType = $event["eventType"];
        if($eventType === "ActivityTaskCompleted"){
            return true;
        }
    }
    return false;
}
```

# Flow FrameWork概要
## SDKメソッドとFlow FrameWorkで提供されているクラス等の関係
スタータ/ワーカは以下のクラスメソッドで実行される

![ruby](https://user-images.githubusercontent.com/1259315/90606249-807ede00-e23a-11ea-8a6a-4aff99e166f9.png)

![hyou](https://user-images.githubusercontent.com/1259315/90606733-2e8a8800-e23b-11ea-87e9-73405a8e3214.png)

## デサイダの実装方法
「AWS::Flow::Workflows」を継承したクラスでワークフローのロジックを簡易に実装可能
https://docs.aws.amazon.com/amazonswf/latest/awsrbflowguide/programming-workflow-patterns.html

### サンプル実装例
3つのアクティビティ（メール送信）をシーケンシャルに実行
※前述のSDKによる実装では、デサイダのロジックをタスクの履歴等からゴリゴリ記載する必要があったが、Flow FrameWorkではそれらを簡易に記載可能

```ruby
class MyMailWorkFlow
  extend AWS::Flow::Workflows

  workflow :send_mails do
    {
        version: "1.0",
        default_execution_start_to_close_timeout: 120
    }
  end
  activity_client(:client) { { from_class: "MyMailActivities" } }

  def send_mails(options)
    client.send_mail1()
    client.send_mail2()
    client.send_mail3()
  end
end
```

# Flow Frameworkサンプル実装検証結果


## メールを3発連続送信(Flow Frame Work)
https://github.com/kuredev/study-swf/tree/master/MyMail/MyMail

|項目|内容|
|:--|:--|
|動作内容|メールを3発連続で実施 |
|確認したこと|ユーティリティを用いたFlow Frame Workの使い方|
|アクティビティ|1つ。メールを送信する|
|ワークフロー|メールを異なるメッセージで3回シーケンシャルに送信|
|エグゼキューション実行方法|ユーティリティ（aws-flow-ruby）|

### アクティビティ実装

```ruby
class MyMailActivities
  extend AWS::Flow::Activities

  activity  :send_mail1, :send_mail2, :send_mail3 do
    {
      version: "1.0"
    }
  end

  def send_mail1()
    send_mail('send_mail1')
  end

  def send_mail2()
    send_mail('send_mail2')
  end

  def send_mail3()
    send_mail('send_mail3')
  end
end
```

### ワークフロー

```ruby
class MyMailWorkFlow
  extend AWS::Flow::Workflows

  workflow :send_mails do
    {
        version: "1.0",
        default_execution_start_to_close_timeout: 120
    }
  end
  activity_client(:client) { { from_class: "MyMailActivities" } }

  def send_mails(options)
    client.send_mail1()
    client.send_mail2()
    client.send_mail3()
  end
end
```

## S3からオブジェクトダウンロード→アップロード(Flow Frame Work)
https://github.com/kuredev/study-swf/tree/master/s3app

|項目|内容|
|:--|:--|
|動作内容| S3から特定のオブジェクトをダウンロードし、ファイル名を変更し、アップロードする |
|確認したこと| ユーティリティを用いないFlow Frame Workの使い方 |
|アクティビティ|2つ<br/>・S3からオブジェクトをダウンロードする<br/>・S3にオブジェクトをアップロードする|
|ワークフロー|・S3からオブジェクトをダウンロードしたら、異なるオブジェクト名でアップロードする|
|エグゼキューション実行方法|コード|

### アクティビティ
#### ダウンロードするアクティビティ

```ruby:s3_download_activity.rb
require 'aws/decider'
require 'aws-sdk-s3'

class S3DownloadActivity
  extend AWS::Flow::Activities

  activity  :download4 do
    {
        version: "1.0"
    }
  end
  def download4(bucket_name, object_name, saved_object_name)
    resource = Aws::S3::Resource.new(
        region: "ap-northeast-1"
    )
    obj = resource.bucket(bucket_name).object(object_name)
    obj.download_file(saved_object_name)
  end
end
```

#### アップロードするアクティビティ

```ruby
require 'aws/decider'
require 'aws-sdk-s3'


class S3UploadActivity
  extend AWS::Flow::Activities

  activity :upload2 do
    {
        version: "1.0"
    }
  end

  def upload2(bucket_name, saved_object_name, upload_object_name)
    resource = Aws::S3::Resource.new(
        region: "ap-northeast-1"
    )
    obj = resource.bucket(bucket_name).object(upload_object_name)
    obj.upload_file(saved_object_name)
  end
end
```

### アクティビティワーカ

#### ダウンロード
```ruby
require 'aws/decider'
require '../flow/s3_download_activity'

swf = AWS::SimpleWorkflow.new
domain = swf.domains["Booking3"]
# アクティビティタスクリスト
active_worker = AWS::Flow::ActivityWorker.new(
    domain.client, domain, "s3-activity-task-list", S3DownloadActivity)
active_worker.start(false)
```

#### アップロード
```ruby
require 'aws/decider'
require '../flow/s3_upload_activity'

swf = AWS::SimpleWorkflow.new
domain = swf.domains["Booking3"]
# アクティビティタスクリスト
active_worker = AWS::Flow::ActivityWorker.new(
    domain.client, domain, "s3-activity-task-list2", S3UploadActivity)
active_worker.start(false)
```

### ワークフロー/ワークフローワーカ

```ruby
require 'aws/decider'
require './s3_download_activity'
require './s3_upload_activity'
require 'bundler/setup'

class S3AppWorkFlow
  extend AWS::Flow::Workflows

  # ワークフローのエントリポイント: s3app
  workflow :s3app do
    {
        version: "1.0", # ワークフローのVersion
        default_execution_start_to_close_timeout: 120
    }
  end

  activity_client(:client){ { from_class: "S3DownloadActivity"} }
  activity_client(:client2){ { from_class: "S3UploadActivity"} }

  def s3app(options)
    client.download4(options[:bucket_name], options[:object_name], options[:saved_object_name])
    client2.upload2(options[:bucket_name], options[:saved_object_name], options[:upload_object_name])
  end
end

swf = AWS::SimpleWorkflow.new
domain = swf.domains["Booking3"]

# デシジョンタスクリスト
# 「DecisionTaskStarted」イベントが開始される
workflow_worker = AWS::Flow::WorkflowWorker.new(
    swf.client, domain, "s3-decition-task-list", S3AppWorkFlow)
workflow_worker.start(true)
```

### スタートイグゼキューション

```ruby
require 'aws/decider'
require 'dotenv'

########
# ① start_workflowを使う
# 前提：ドメインとワークフロータイプが作成済み
Dotenv.load
p ENV['BUCKET_NAME']

input = {
    bucket_name: ENV['BUCKET_NAME'],
    object_name: "test_image.jpg",
    saved_object_name: "./test_image2.jpg",
    upload_object_name: "test_image2.jpg"
}

opts = {
    domain: "Booking3",
    version: "1.0",
    execution_method: "s3app",
    execution_start_to_close_timeout: 60,
    task_start_to_close_timeout: 60
}

# WorkFlow名、INPUT、オプション
## 指定のWorkFlow Typeを事前に作成しておかないとエラーになる
### ワークフロータイプ： s3app-workflow.download_from_s3
AWS::Flow::start_workflow("S3AppWorkFlow", input, opts)
```

### 実行方法

```
$ ruby ../starter.rb
$ ruby s3app_workflow_worker.rb
$ ruby s3_download_acivity_worker.rb
$ ruby s3_upload_acivity_worker.rb
```

# Tips

## 複数ワークフローやアクティビティを登録しておく方法

以下のようにワークフローワーカを作成するときに各ワークフローやアクティビティを複数登録しておく
※ワークフロータイプやアクティビティタイプはあらかじめSWFに登録しておかないとダメ

```ruby
# ワークフロータスクリスト
workflow_worker = AWS::Flow::WorkflowWorker.new(
    swf.client, domain, "s3-decition-task-list", *[S3AppWorkFlow2, S3AppWorkFlow])
# アクティビティタスクリスト
active_worker = AWS::Flow::ActivityWorker.new(
    domain.client, domain, "s3-activity-task-list2", *[S3UploadActivity, S3UploadActivity2] )
```

ワークフローイグゼキューション実行時に引数にワークフローを指定する（↓だと `S3AppWorkFlow` ）
```
AWS::Flow::start_workflow("S3AppWorkFlow", input, opts)
```

例えば、 kanrinmaru では以下の箇所でワークフロータイプを指定している

https://github.com/serverworks/kanrinmaru/blob/35c1d6425a2b4a36acc904cbdb18e7e752d6a323/app/kanrinmaru/trigger_jobs/start_swf_workflow.rb#L137

### 参考
https://github.com/kuredev/study-swf/tree/master/s3app

## 素のSDKでワークフローの完了までの処理(SDK)
https://github.com/kuredev/SWF-Sample/tree/master/MySample

|項目|内容|
|:--|:--|
|動作内容|イグゼキキューションが完了するまでのサンプル実行（アクティビティは空） |
|確認したこと|SWFのメソッド（API）名と、ワークフローが完了するまでの流れおよびイベントタイプの関連性|
|アクティビティ|無し※アクティビティワーカがアクティビティタスクリストをポーリングする処理はあるが、アクティビティの処理は空。　[参考](https://github.com/kuredev/SWF-Sample/blob/master/MySample/worker.php)|
|ワークフロー|1つでも「ActivityTaskCompleted」があれば、ディサイダが、デシジョンタイプ「CompleteWorkflowExecution」を返答。無ければデシジョン「ScheduleActivityTask」を返答（アクティビティタスクリストにアクティビティがスケジュールされる）。　[参考](https://github.com/kuredev/SWF-Sample/blob/master/MySample/decider.php)|
|エグゼキューション実行方法|startWorkflowExecutionメソッドを実行。　[参考](https://github.com/kuredev/SWF-Sample/blob/master/MySample/workflowexecution.php)|

### SWFで提供されるもの

|用語|説明|
|:--|:--|
|ドメイン| アクティビティやワークフローが管理される単位|
|ワークフロー| アクティビティの実行される処理の流れ|
|ワークフローエグゼキューション| ワークフローの実行単位|
|アクティビティタイプ| アクティビティの型（枠組み）|
|デシジョンタスクリスト（ディサイダータスクリスト）|デシジョン（次にどんなアクションを実行するか）が管理されるキュー |
|アクティビティタスクリスト| 次に実行されるアクティビティが管理されるキュー|

### 利用者で実装/動作させるもの

|用語|説明|
|:--|:--|
|ワークフロースタータ| イグゼキキューションを実行する|
|アクティビティ| 実際にタスクを処理するプログラムの実体|
|デサイダ| 次のアクション（例：アクティビティを実行する、イグゼキキューションを完了する）|
|アクティビティワーカ|アクティビティをスケジュールする|
|ワークフローワーカ|ワークフロー（ディサイダ）をスケジュールする|