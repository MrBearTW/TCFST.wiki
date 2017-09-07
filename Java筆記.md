### 那些J什麼的
JDK{JRE[JVM]}
JDK Java SE Development Kits開發工具{JRE Java執行環境[JVM Java虛擬機器]}
Java EE  ：  Java Platform,Enterprise Edition(包含JSP Servlet)

### 8種型態

    整數       浮點數         字元     布林
8   byte                             boolean
16  short                   char
32  int        float
64  long       double

32位元(4位元組)  int 

128 64 32 16 8 4 2 1 .  0.5 0.25 0.125

-
1位元組 = 1 Byte = 8 bit
1位元 = 1bit
ADSL = ?? bps (加網路衰減除以10)
-

強型別
123+123=246
弱型別
123+123=
可能是123123或246

### 邏輯運算
==  是否等於
!=  是否不等於

&& || 為短路運算子
&& 一者為false，則全為false
|| 一者為true ，則全為true

### 位元運算(7個)

      128 64  32  16  8  4  2  1
    7   0  0   0   0  0  1  1  1
&   3   0  0   0   0  0  0  1  1
___________________________________
        0  0   0   0  0  0  1  1

      128 64  32  16  8  4  2  1
    7   0  0   0   0  0  1  1  1
|   3   0  0   0   0  0  0  1  1
___________________________________
        0  0   0   0  0  1  1  1 

^ (XOR) 互斥
0 XOR 0   0
1 XOR 0   1
0 XOR 1   1
1 XOR 1   0
不一樣1  一樣0

開頭 0正1負
01111111 +127
10000000 -128

~ 補數

>>右移  右移後  其他補原本的0或1
<<左移  左移後  其他補0

>>>正右移


++i  先取值，再加一
i++  先加一，再取值


## 流程控制
敘述式
選擇式
迴圈式

### if else

### switch
只能判斷 byte short int char String Enum

### for(  ;  ;  )
for( 1 ; 2 ; 4 ){3}
for(初始值;布林判斷式;計算){執行}

1
while(2)
(34)

break     跳離最接近的迴圈
continue  跳過最接近的迴圈一次

b_label:{}  break b_label
c_label:


# Ch4 認識物件
套件(package)
  └類別(class)  ------->產出物件
    ├屬性(field)
    ├建構子(constructor)
    └方法(method)
Ex.   Date  date    =        new         Date();
 //  類別  物件    指派   跟記憶體要空間  建構子
 // class object



***********************************
import java.util.*;
public class HW1{
    public static void main(String args[]){

    int x =(int) (Math.random()*10+1);  //x is answer

        
        Scanner scan = new Scanner(System.in);
        System.out.println("GUESS?");
        int y  = scan.nextInt();
        System.out.println("Your Guess: "+y);


//    System.out.println("Answer: "+x);

//********************************************** */
/*
for (int i=0;i<10;i++) {
    System.out.print(i+" ");
}
        while (j<10) {
            System.out.print(j+" ");
            j++;
        }
*/
//********************************************** */

/*
    for (int z=1;x!=y;z++) {
        System.out.println("Wrong ,"+y+" is your guess,"+z+" Time Guess");
    }
*/
        int z=1;
        for (;x!=y;) {
    //        if (x!=y){

                        System.out.println("Wrong ,"+"this is your "+z+" Time Guess");
                        //System.out.println("Answer: "+x);
                                if (x>y) {
                                System.out.println("Guess Bigger");
                               }else{
                                System.out.println("Guess Smaller");
                               }
                        z++;
                
                Scanner scan2 = new Scanner(System.in);
                System.out.println("GUESS? Again");
                y  = scan2.nextInt();
                System.out.println("Your Guess: "+y);


    //                }
    //            else{
    //              System.out.println("Good Job ,"+"this is your "+z+" Time Guess");
    //              System.out.println("Answer: "+x);
    //                }
                }
                System.out.println("Correct ,"+"this is your "+z+" Time Guess");
                System.out.println("Answer: "+x);

                   
       //     }

         
           
    }
}