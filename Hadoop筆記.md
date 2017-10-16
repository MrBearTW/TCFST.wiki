
# YARN
Batch
Interactive
Online
Streaming


## 用CentOS建立master node
Master node建議8G
Worker node建議4G
建立虛擬硬碟>>VMDK格式>>動態配置>>建議48GB>>GPU兩核>>網路一張網卡(『僅限主機』介面卡)
掛載虛擬光碟(CentOS iso檔案)

啟動虛擬主機>>English>>美式鍵盤>>Basic Storage Devices>>Yes,discard any data
Hostname:
Taipei Time
設定ROOT密碼：

Creat Custom Layout>>
1.Mount point:/boot    ext4    200MB    fixed size
2.選swap後就會反灰    swap    200MB    fixed size
3.Mount point:/    ext4    Fill to maximum allowable size

>>format>>選Desktop模式

License check
建立使用者帳號密碼
選NTP Server
Kdump選預設

登入

設定網路
改IPv4
Address:192.168.56.101
Netmask:24
Gateway:192.168.56.1(對應到援主機的虛擬網路卡IP位置)

### 切換成root身份
>su root

### 關防火牆
>setup

第二個Firewall configuration  空白鍵調整成關閉

### 改swappiness

改swappiness=1(預設=60)
>sysctl -w vm.swappiness=1

查看
>cat /proc/sys/vm/swappiness
>vim /etc/sysctl.conf

VIM編輯器

'''
K上J下L左H右
O寫入新的一行
I進入編輯模式
dd刪除一整行
ESC後
:wq 存檔離開
:q! 不存檔離開
'''

改成重新開機就會是=1


修改/sys/kernel/mm/redhat_transparent_hugepage/defrag 開機時會讀到的記憶體管理參數(官方建議關閉)

'''
>  覆蓋
>> append
'''

寫入開機的設定檔中
>echo "never > /sys/kernal/mm/redhat_transparent_hugepage/de">> /etc/rc.local


### 修改selinux(一種安全性設定，沒有disable的話，修改設定不會儲存)