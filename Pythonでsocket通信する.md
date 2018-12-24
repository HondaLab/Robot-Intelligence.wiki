====== Noblocking UDP socket通信 ======
下の例では、送受信のたびに、関数のなかでソケットインスタンスを作っていたが、
ソケットはsend/recvのたびに新たにつくる必要はない。

ここでは、class 内のコンストラクタでソケットを作る。
class メソッドでsend/recvを行う。
つまり、インスタンスを作ったときにいちどだけソケットオブジェクトが生成されて、
以降はそのソケットに対してsend/recvを行う仕様とする。

ソケット生成に関するオーバーヘッドが軽減されると予想されるが、実際はどうかな？


{{ :5.ノート・note:python_note:sock4robot.py |}}
{{ :5.ノート・note:python_note:udp_send.py |}}
{{ :5.ノート・note:python_note:udp_recv.py |}}
==== UDP send ====
python2では、str()を送っていたが、**python3では** .encode('utf-8')でbyte型に変換してから送る。
参考：https://python.civic-apps.com/python3-bytes-str-convert/

udp_send.py
```
  import socket
  import random
  import time
  
  def udp_send(val,HOST,PORT):
     udp = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
     udp.sendto(val.encode('utf-8'),(HOST,PORT))
  
  if __name__=='__main__':
     host = '127.0.0.1'  # 送り先のアドレス
     port = 50000
     i=0 
     start=time.time()
     while time.time()-start<10 :
        message = str(random.randint(1,10000))
        print("{0:6.2f} {1:s}".format(time.time()-start,message))
        udp_send(message,host,port)
        time.sleep(0.1)
        i=i+1
```

==== UDP recv ====
  import socket
  
  def udp_recv(HOST,PORT):
     udp = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
     udp.bind((HOST,PORT))
     data = udp.recv(4096)
     #print(data)
     return data.decode('utf-8')
  
  if __name__=='__main__':
     import time
  
     host = '127.0.0.1'　# 自ホストのアドレス
     port = 50000
     i=0 
     start=time.time()
     while time.time()-start<10 :
        print(i,udp_recv(host,port))
        i=i+1


==== python --> C UDP通信 ====
基地Debianと飛行ロボットとの間のスロットル値とセンサーデータなどの通信には，PVMを利用していた．
また，センサープログラム(srf02, pixy, など)が得たデータを，haute.c (飛行ロボット)に送信するのもPVMを通じて行っている．

PVMを利用するためには，PVMを起動し，そのなかに基地Debianと飛行ロボットのそれぞれのホストが追加されている必要が有る．
また，PVMはfortranか，Cからしか呼び出すことが出来ない．
pythonでセンサー情報を読み取った場合など利用できない．

たとえば，動画データからカラー物体の情報をpythonで読み取ったとき，そのデータをhaute.cなどc言語で書かれたプログラムに送りたい．
その情報（位置データ）をもとに飛行ロボットの軌道制御が可能になる可能性が有る．

カラー物体のトラッキングはPython+OpenCVで行ったとする．
つまり，**pythonからsendしたデータを，Cでrecv**しなければならない．


udpを使うメリット
  *内部処理が少なく高速
  *アプリケーション側で再送などを自由に決められる．
  *ブロードキャスト（もちろん１対１通信にも使える）

udpのデメリット
  *再送されないので，信頼性低下
  *アプリ側で対処する必要

pythonでudp sendするプログラム例
{{:fsfrb研究ログ2017:udp-send1.py|}}
**アドレスには送り先ホストのアドレスを指定する**


Cでudp recvプログラム例
{{:fsfrb研究ログ2017:udp-recv1.c|}}
**アドレスには自ホストのアドレスを指定する**


 --- //[[:webmaster_localhost|Yasushi Honda]] 2017/10/03 21:47//


==== Socket を利用してreplotループを止める ====
ためには，下記の２つのpythonプログラムを同時に実行している状態で，
一番下のstop_all_replot.pyを実行する．

graph3_socket.py

  # -*- coding: utf-8 -*-
  #!/usr/bin/python
  # graph3_socket.py
  # CC-BY-SA Y.Honda 2017 3/24
  
  import Gnuplot, time
  import socket
  import threading
  import datetime
  
  HOST = '127.0.0.1'
  PORT = 50007
  
  # IPv4/TCP のソケットを用意する
  s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
  
  s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
  # 繰り返して同じ(HOST,PORT)を使うために，SO_REUSEADDRオプションが必要
  
  s.bind((HOST, PORT))
  s.listen(1)
  
  gp=Gnuplot.Gnuplot()
  gp('set term x11 size 440,350 position 830,0 background rgb "lightgray"')
  gp('set title "Accelaration (Angle)" textcolor rgb "black"')
  gp('set grid lc rgb "black"')
  gp('set border 15 lt 4 lc rgb "black"')
  gp('set key textcolor rgb "black"')
  
  t=0
  gp("y=0")
  gp('set label sprintf("%5.1f sec",y) at graph 0.1,0.9')
  gp("pi=acos(-1.0)")
  gp("set yrange [-pi:+pi]")
  gp("set xlabel '(sec)' textcolor rgb 'black'")
  gp("set ylabel '(rad)' textcolor rgb 'black'")
  gp("plot '< tail -50 /tmp/basse.dat' u 1:($2) w lp t 'X', '< tail -50 /tmp/basse.dat' u 1:($3) w lp t 'Z'")
  data = "plot"
  while data=="plot":
     time.sleep(0.2)
     gp('unset label 1')
     gp('set label sprintf("%5.1f sec",y) at graph 0.1,0.9 textcolor rgb "black"')
     gp("replot")
     gp("y=y+0.2")
     t+=1;
     conn, addr = s.accept()
     data = conn.recv(1024)
     conn.close()
  
  s.close()

socket_send.py

  # -*- coding: utf-8 -*-
  # 参考  http://blog.livedoor.jp/sce_info3-craft/archives/9297948.html
  # socket_send.py
  import socket
  import time
  
  HOST = '127.0.0.1'    # The remote host
  PORT = 50007 # The same port as used by the server
  
  while 1:
     time.sleep(0.2)
     # IPv4/TCP のソケットを用意する
     s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
     s.connect((HOST, PORT))
     s.send('plot')
     s.close()
  
  s.close()

socket_send.pyはgraph3_socket.pyに'plot'という文字列を送り続ける．
graph3_socket.pyは受け取った文字列'data'が'plot'であるかぎり，replotのループをつづける．
このループを止めるためには，下記の stop_all_replot.pyを実行する．

  # http://blog.livedoor.jp/sce_info3-craft/archives/9297948.html
  import socket
  import time
  
  HOST = '127.0.0.1'    # The remote host
  PORT = 50007 # The same port as used by the server
  
  s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
  try: 
     s.connect((HOST, PORT))
     s.send('stop')
     data = s.recv(1024)
     s.close()
  except:
     s.close()
  
  #HOST = '127.0.0.1'    # The remote host
  PORT2 = 50008 # The same port as used by the server
  
  s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
  try:
     s.connect((HOST, PORT2))
     s.send('stop')
     data = s.recv(1024)
     s.close()
  except:
     s.close()

stop_all_replot.pyの中のtry: except:は受け取り側のプログラムが動いていなくて，connectに失敗した時，
処理がそこで止まってしまうので，そうならないように必要である．

socket_send.pyは無限ループ内でsendし続けているが，受け取り側のgraph3_socket.pyが停止すると，connectに
失敗して自らエラーを出力して停止する．
これでも問題は発生していないが，エラーではなく停止できる方が良いかもしれない．

この例は，Pythonでsocket通信を利用してプログラム間で様々なデータのやり取りや，ダイナミックな処理を行う可能性
を示している．
(2017 3/31)

==== 参考 ====

   *http://blog.amedama.jp/entry/2017/03/29/080000 (Nonblocking)
   *http://memo.saitodev.com/home/python_network_programing/#id3 (UDP)
   *http://gihyo.jp/admin/serial/01/net_prac_tech/0007 TCPとUDPの違い説明

{{tag>python_note labo_note }}

==== Python Note ====
{{topic>python_note}}
