jmap -histo:live 15906 >> jvm.txt

查看线程命令
jstack 15906 >> thread.txt
统计线程命令
jstack 15906 |grep admin-client-network-thread |wc l
jstack 15906 | grep blocked | wc -l
jstack 15906 | grep deadlock  | wc -l
jstack 15906 | grep runnable   | wc -l