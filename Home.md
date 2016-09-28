## GenomonPipelineをAzureで動かす

1. テンプレートを使用して、lusterサーバを作成します  
https://azure.microsoft.com/en-us/marketplace/partners/intel/lustre-cloud-edition-evaleval-lustre-2-7/

2. テンプレートを使用して、luster clientを作成します  
https://github.com/Azure/azure-quickstart-templates/tree/master/intel-lustre-clients-on-centos  
※注意点：deploy時にluster MSGのアドレスを間違えないように入力すること！プライベートネットワークのアドレスになります。

3. azuredeploy.shを実行しTorqueをインストールします
```
# azure-quickstart-templates-master/torque-clusterに移動し
# azuredeploy.shを実行します
Usage: $0 MASTER_NAME MASTER_IP WORKER_NAME WORKER_IP_BASE WORKER_IP_START NUM_OF_VM ADMIN_USERNAME ADMIN_PASSWORD TEMPLATE_BASE
sudo sh azuredeploy.sh lustreclient0 10.N.N.N lustreclient 10.N.N. N N kchiba $PW "https://raw.githubusercontent.com/Azure/azure-quickstart
-templates/master/torque-cluster/"

# このURLのテンプレートに含まれているshellを一部変更して使用しています．
# https://github.com/Azure/azure-quickstart-templates/archive/master.zip
```

4．azuredeploy.worker.shを実行しWorkerノードにTorqueをインストールします
```
Usage: $0  ADMIN_USERNAME ADMIN_PASSWORD WORKER_NAME WORKER_IP
sudo sh azuredeploy.worker.sh kchiba $PW lustreclient1 10.N.N.N
# 全てのworkerノードで実行する．
# ここまでがAzure Templeteを使用して実行した設定になります
```

5．azuredeploy.worker.custom.shを実行しWorkerノードにTorqueを実行するための設定をします．ネットワークの設定もします．
```
sudo sh azuredeploy.worker.custom.sh kchiba $PW lustreclient0 lustreclientN
ssh-keyscan -H lustreclient0 > ~/.ssh/known_hosts
sshpass -p $PW ssh-copy-id lustreclient0
# 全てのworkerノードで実行する．
```

6．qsub実行時に投入できる各ノードの最大コア数の設定をします  
各ノードの最大コア数とnp=Nを一致させてください．
```
$sudo vi /var/spool/torque/server_priv/nodes  
lustreclient0  
lustreclient1 np=16  
lustreclient2 np=16  
lustreclient3 np=16  
・・・  
lustreclientN np=16  
```

7．Torqueの再起動
lustreclient0のpbs_monは使用しないのでkillしておきましょう．
```
# pbs_serverの再起動
sudo service pbs_server restart
# pbs_schedを再起動する.
kill $pid
sudo env "PATH=$PATH" pbs_sched
```

8．マウントポイントの権限がないので変更します.
```
sudo 777 /mnt/scratch
```

9．コネクション数が足りなくなる場合は増やしておきましょう．
```
vi /etc/ssh/sshd_config
# このなかの「MaxStartups」を設定しておくのがよいらしい.
# 見たら、コメントアウトされてたので、「＃」マークを削除.
# リスタート
sudo service sshd restart
```
10．テストシェルでqsubする.    
全てのサーバが動いているかチェックします、array jobの数を調整して実行しましょう。
```
# 例8コアｘ4ノード=32並列で実行してます．
qsub -t 1-32 -o /mnt/scratch -e /mnt/scratch qsub_test.sh (edited)
```

## ここまででlustreとTorqueの設定完了.

11．drmaa本体のインストール
```
# pipインストール(DRMMAもpipでインストールする.
sudo yum install epel-release
sudo yum install python-pip
sudo pip install pip --upgrade
# DRMAAをインストールする (ローカルユーザでインストールしました）
pip install --user
```

12．pbs用のライブラリ設定
```
wget https://sourceforge.net/projects/pbspro-drmaa/files/pbs-drmaa/1.0/pbs-drmaa-1.0.19.tar.gz
tar xzvf pbs-drmaa-1.0.19.tar.gz
./configure --prefix=/home/kchiba/install/pbs-drmaa && make
# 設定をする
mkdir  /mnt/scratch/.drmaa/
chmod 777 /mnt/scratch/.drmaa/
# .bashrcに記載する
export DRMAA_LIBRARY_PATH=/home/kchiba/install/pbs-drmaa-1.0.19/pbs_drmaa/.libs/libdrmaa.so
export PBS_DRMAA_CONF=/home/kchiba/install/pbs-drmaa-1.0.19/pbs_drmaa/pbs_drmaa.conf.example
 
# pbs_drmaa.confの内容を変更する
#wait_thread: 1,
pbs_home: "/var/spool/torque",
#pool_delay: 5,
user_state_dir: "/mnt/scratch/.drmaa"
```

13．queueを新しく作成する    
デフォルトqueueだとwall timeが1時間なので、新しいqueueをつくった方が良い.
```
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
```

14．テストスクリプトを実行してみる.
```
$ cd test
$ python drmaa_test.py
```

## ここからGenomonRNA設定

・Genomon2のインストール
scp -r kchiba@genomon-client.japaneast.cloudapp.azure.com:/home/kchiba/tools/GenomonPipeline-2.3.0 .
python setup.py install --user
・ruffusのインストール
scp -r kchiba@genomon-client.japaneast.cloudapp.azure.com:/home/kchiba/tools/ruffus-2.6.3 .
python setup.py install --user
・pysamのインストール
sudo yum install python-devel
export PYTHONPATH=/mnt/scratch/genomon/python2.7/lib/python:/mnt/scratch/genomon/python2.7/lib64/python
python setup.py install --home=/mnt/scratch/genomon/python2.7

・データベースの移動
scp -r kchiba@genomon-client.japaneast.cloudapp.azure.com:/mnt/scratch/genomon/database /mnt/scratch/genomon
・ツールの移動 
scp -r kchiba@genomon-client.japaneast.cloudapp.azure.com:/mnt/scratch/genomon/tools /mnt/scratch/genomon
・入力データの移動
scp -r kchiba@genomon-client.japaneast.cloudapp.azure.com:/mnt/scratch/genomon/input_data /mnt/scratch/genomon

・fusionfusionのインストール
mkdir /mnt/scratch/genomon/python2.7
python setup.py install --home=/mnt/scratch/genomon/python2.7

テスト実行
./genomon_pipeline rna csv/mcf7_test.csv /mnt/scratch/genomon/output_data/mcf7_test rna_genomon_share2.cfg

*STARのスレッド数が異なると、結果が微妙にことなるので注意です

-------------------------
GenomonDNA設定

scipy.specialのインストール
pip install numpy --prefix=/mnt/scratch/genomon/python2.7
pip install scipy --prefix=/mnt/scratch/genomon/python2.7
pip install pytz --prefix=/mnt/scratch/genomon/python2.7
pip install python-dateutil --prefix=/mnt/scratch/genomon/python2.7
pip install pandas --prefix=/mnt/scratch/genomon/python2.7

・mutation call やSVのインストール
cd GenomonFisher-0.1.1/
python setup.py install --home=/mnt/scratch/genomon/python2.7
cd EBFilter-0.1.2/
python setup.py install --home=/mnt/scratch/genomon/python2.7
cd ../GenomonMutationAnnotator-0.1.0/
python setup.py install --home=/mnt/scratch/genomon/python2.7
cd GenomonMutationFilter-0.1.0/
python setup.py install --home=/mnt/scratch/genomon/python2.7
cd GenomonPostAnalysis-1.1.0/
python setup.py install --home=/mnt/scratch/genomon/python2.7
cd GenomonSV-0.4.1/
python setup.py install --home=/mnt/scratch/genomon/python2.7
cd mutation_util-0.3.0/
python setup.py install --home=/mnt/scratch/genomon/python2.7
cd sv_utils-0.4.0beta2
python setup.py install --home=/mnt/scratch/genomon/python2.7
cd PyVCF-0.6.8
python setup.py install --home=/mnt/scratch/genomon/python2.7

bashrcをtorque clientに渡す
scp /home/kchiba/.bashrc kchiba@lustreclient1:/home/kchiba 
scp /home/kchiba/.bashrc kchiba@lustreclient2:/home/kchiba
scp /home/kchiba/.bashrc kchiba@lustreclient3:/home/kchiba

QCの為のインストール
sudo yum install cpan
sudo yum install perl-Time-HiRes
sudo cpan install Try::Tiny
sudo cpan install autodie
sudo cpan install IPC::System::Simple
sudo cpan YAML
sudo cpan install Module::Build
sudo cpan install /Const::FAST/
sudo cpan install Env
sudo cpan install File::Which
sudo yum install git
sudo yum install ncurses-devel
sudo yum install gd-devel
sudo cpan LWP::UserAgent
sudo cpan install Bio::Perl
/mnt/scratch/genomon/tools/Bio-DB-HTS-2.4
sudo perl INSTALL.pl
sudo cpan install JSON

実行時にはhtsllibのインストールが必要
export LD_LIBRARY_PATH=/mnt/scratch/genomon/tools/htslib-1.3 (edited)
