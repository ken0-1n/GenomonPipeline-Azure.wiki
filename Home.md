GenomonPipelineをAzureで動かす

1. テンプレートを使用して、lusterサーバを作成する
https://azure.microsoft.com/en-us/marketplace/partners/intel/lustre-cloud-edition-evaleval-lustre-2-7/

2. テンプレートを使用して、luster clientを作成する
https://github.com/Azure/azure-quickstart-templates/tree/master/intel-lustre-clients-on-centos
※注意点：luster MSGのアドレスを間違えないように記入すること！

3. Torque クラスターのテンプレートに含まれているshellを使用して、Torqueをインストールする
$ mkdir install
$ cd install
$ wget https://github.com/Azure/azure-quickstart-templates/archive/master.zip
$unzip master.zip
$cd azure-quickstart-templates-master/torque-cluster/

$vi azuredeploy.sh  #中身を書き換える
WORKERの設定をしている部分を削除する。WORKERの設定をしている箇所は別のシェルを実行する。
start pbs_momの部分を削除する。pbs_momはTorqueマスターノードには必要ないため。

Usage: $0 MASTER_NAME MASTER_IP WORKER_NAME WORKER_IP_BASE WORKER_IP_START NUM_OF_VM ADMIN_USERNAME ADMIN_PASSWORD TEMPLATE_BASE
sudo sh azuredeploy.sh lustreclient0 10.N.N.N lustreclient 10.N.N. N N kchiba $PW "https://raw.githubusercontent.com/Azure/azure-quickstart
-templates/master/torque-cluster/"

先ほど削除した、WORKERの設定部分を実行する。削除した部分を azuredeploy.worker.sh として作成。

Usage: $0  ADMIN_USERNAME ADMIN_PASSWORD WORKER_NAME WORKER_IP
sudo sh azuredeploy.worker.sh kchiba $PW lustreclient1 10.N.N.N
※Workerの分だけ実行する．

ここまでがAzure Templeteを使用して実行した設定になります
-------------------------------------

ここからは、自力で設定をしていくことになります。
４．Torqueの追加設定
sudo sh azuredeploy.worker.custom.sh kchiba $PW lustreclient0 lustreclientN
※Workerの分だけ実行する．

＃全てのwokerノードで実行
ssh-keyscan -H lustreclient0 > ~/.ssh/known_hosts
sshpass -p $PW ssh-copy-id lustreclient0

5 最大コア数の設定をする。
sudo vi /var/spool/torque/server_priv/nodes
lustreclient0
lustreclient1 np=16
lustreclient2 np=16
lustreclient3 np=16
・・・
lustreclientN np=16

6. 再起動
lustreclient0のpbs_monはkillしておく
pbs_schedを再起動する。kill + sudo env "PATH=$PATH" pbs_sched
sudo service pbs_server restart
sudo env "PATH=$PATH" pbs_sched

7．マウントポイントの権限がないので変更する。
sudo 777 /mnt/scratch

8. コネクション数が足りなくなる
/etc/ssh/sshd_config
このなかの「MaxStartups」を設定しておくのがよいらしい。
見たら、コメントアウトされてたので、「＃」マークを削除。
リスタート
sudo service sshd restart

9．テストシェルでqsubする。
qsub -t 1-32 -o /mnt/scratch -e /mnt/scratch qsub_test.sh (edited)

ここまででlustreとTorqueの設定完了。
-------------------------------

pbs drmaaのインストール(drmaa本体と、pbs用のライブラリの2点のインストールが必要)

・drmaa本体のインストール
pipインストール(DRMMAもpipでインストールする。
sudo yum install epel-release
sudo yum install python-pip
sudo pip install pip --upgrade
DRMAAをインストールする (ローカルユーザでインストールしました）
pip install --user

・pbs用のライブラリ設定
wget https://sourceforge.net/projects/pbspro-drmaa/files/pbs-drmaa/1.0/pbs-drmaa-1.0.19.tar.gz
tar xzvf pbs-drmaa-1.0.19.tar.gz
./configure --prefix=/home/kchiba/install/pbs-drmaa && make
設定をする
mkdir  /mnt/scratch/.drmaa/
chmod 777 /mnt/scratch/.drmaa/
export DRMAA_LIBRARY_PATH=/home/kchiba/install/pbs-drmaa-1.0.19/pbs_drmaa/.libs/libdrmaa.so
export PBS_DRMAA_CONF=/home/kchiba/install/pbs-drmaa-1.0.19/pbs_drmaa/pbs_drmaa.conf.example

pbs_drmaa.confの内容
#wait_thread: 1,
pbs_home: "/var/spool/torque",
#pool_delay: 5,
user_state_dir: "/mnt/scratch/.drmaa"

・queueの設定、デフォルトqueueだとwall timeが1時間なので、新しいqueueをつくった方が良い。
$ sudo /usr/local/bin/qmgr
[sudo] password for kchiba:
Max open servers: 9
Qmgr: create queue genomonq
Qmgr: set queue genomonq queue_type = Execution
Qmgr: set queue genomonq enabled = True
Qmgr: set queue genomonq started = True
Qmgr: set queue genomonq resources_max.ncpus = 16
Qmgr: set server default_queue = genomonq
Qmgr: set queue genomonq resources_default.walltime = 172800

・テストスクリプトを実行してみる。
python drmaa_test.py (edited)

