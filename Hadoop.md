
# YARN
Batch
Interactive
Online
Streaming




改網路設定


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
ESC後
:wq存檔離開
:q!不存檔離開
'''

改成重開機就會是=1


修改/sys/kernel/mm/redhat_transparent_hugepage/defrag 開機時會讀到的記憶體管理參數(官方建議關閉)

'''
>  覆蓋
>> append
'''

寫入開機的設定檔中
>echo "never > /sys/kernal/mm/redhat_transparent_hugepage/de">> /etc/rc.local


### 修改selinux(一種安全性設定，沒有disable的話，修改設定不會儲存)