記憶體8G
硬碟40G
共用剪貼簿：雙向
CPU雙核
掛載虛擬光碟

網卡1.NAT可以對外連線
網卡2.『僅限主機』介面卡
啟動

選英文
調時間
Softeare sellection點進去選GNOME Desktop
Installation Destination點進去確認硬碟容量
開始安裝
設定root和使用者帳號密碼
reboot
LICENSE ACCEPTED
開啟兩張網卡  網路卡1.    網路卡2.確定是DHCP  設定HOSTNAME(設定玩按APPLY)
開啟Terminal檢察IP
>ifconfig
192.168.56.101(內網虛擬主機和WIN主機連線用)
10.0.2.15(給需擬主機連外網)

改設定檔案新增幾行在最下面
進入編輯
>vi ~/.bashrc
'''
export JAVA_HOME=/usr/lib/jvm/java-1.8.0
export PATH=$PATH:$JAVA_HOME/bin
export CLASSPATH=.:$JAVA_HOME/jre/lib:$JAVA_HOME/lib:$JAVA_HOME/lib/tools.jar
'''

跑JAVA更新
>yum install -y java-1.8.0-openjdk-devel




SparkContext
Spark的進入點
2.0之後進入點可以

Scala初探
https://www.slideshare.net/vitojeng/scala-introduction-58687872
val可重新定義
'''

'''：中間可插入
S""：會帶入後面的參數
raw：太生了

# Part2
RDDs


書
課程會函蓋CH4~9
今天上CH2~3
下次上4~6
