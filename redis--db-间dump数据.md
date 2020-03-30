#!/bin/bash
src_ip=129.1.9.45
src_port=6379
src_db=11
dest_ip=129.1.9.45
dest_port=6379
dest_db=15
pw=root1234
redis-cli -h $src_ip -p $src_port -a $pw -n $src_db scan 0 > key.txt
a=`head -1 key.txt`
while [ $a -ne 0 ]
do
  while read line
  do
     if [[ "$a" != "$line" ]]; then
       redis-cli -h $src_ip -p $src_port -a $pw -n $src_db --raw dump $line | perl -pe 'chomp if eof' | redis-cli -h $dest_ip -p $dest_port -a $pw -n $dest_db -x restore $line 0
    echo "migrate key $key"
     fi
  done < key.txt
  redis-cli -h $src_ip -p $src_port -a $pw -n $src_db scan $a > key.txt
  a=`head -1 key.txt`
  sleep 1
done
