# Ch1
學3.5之後就對了，2就先放生

安裝預設會裝到C:\Users\user\AppData\Local\Programs\Python
不是一般的ProgramFile

# Ch2
REPL Read-Eval-Print-Loop = Python Shell

保留字Keywords只有Non True False是大寫

每一個.py檔本身就是一個模組Module

套件Package資料夾內要建立一個__init__.py的檔案，空白也沒關係
多個模組+設定檔=套件

進入REPL
>import sys
>sys.path
看目前path有哪一些

>sys.path.append('c:\\JavaSpace\\Python')
加入之後可以直接呼叫模組，要兩個\\





# Ch3
type()  知道型態
int(True)=1    T和F要大寫
int(False)=0
oct()   轉八進位
hex()   轉十二進位
bin()   轉二位
ord('')  求編碼
bool() 0、空值、空字串、空Tuple、空字典、空清單-->回傳False，其他回傳True
複數型態 a + 3j  型態為complex  (因為i常被拿去做電流相關用途)

\\ 反斜線
\n 換行
\0 空字元
\t TAB

print('',sep=' ',end='\n')  
end預設是換行，不換的話end=''就可
sep分隔預設是空一格

%%才能在字串中使用%

{}佔位符號

[]List清單(陣列)
vs.
{}Set集合  無加入的順序，且不能重複
vs.
()Tuple 建立後就不能變動了

{'':}Dict字典 {'A':5566,'B':9487}



# Ch4 
縮排決定結構  Tab Space不要開玩笑亂用

for in :

https://googoodesign.gitbooks.io/-ezpython/content/chapter_2.html

