
# OS-Linux-commands-Shell-scripting
Operating systems Lab exercise
# Linux commands-Shell scripting
Linux commands-Shell scripting

# AIM:
To practice Linux Commands and Shell Scripting

# DESIGN STEPS:

### Step 1:

Navigate to any Linux environment installed on the system or installed inside a virtual environment like virtual box/vmware or online linux JSLinux (https://bellard.org/jslinux/vm.html?url=alpine-x86.cfg&mem=192) or docker.

### Step 2:

Execute the following commands

### Step 3:

Testing the commands for the desired output. 

# COMMANDS:
### Create the following files file1, file2 as follows:
cat > file1
```
chanchal singhvi
c.k. shukla
s.n. dasgupta
sumit chakrobarty
^d
```
cat > file2
```
anil aggarwal
barun sengupta
c.k. shukla
lalit chowdury
s.n. dasgupta
^d
```
### Display the content of the files
cat < file1
## OUTPUT
<img width="308" height="166" alt="image" src="https://github.com/user-attachments/assets/a958bfdd-8030-423c-ba2b-d407fe86ccc5" />



cat < file2
## OUTPUT
<img width="293" height="159" alt="image" src="https://github.com/user-attachments/assets/02d7fd86-8ddb-4f69-b5df-46028ca68279" />


# Comparing Files
cmp file1 file2
## OUTPUT
 <img width="318" height="62" alt="image" src="https://github.com/user-attachments/assets/80d5bcb4-2125-440f-a0ce-c772fcd69fab" />

comm file1 file2
 ## OUTPUT
<img width="342" height="176" alt="image" src="https://github.com/user-attachments/assets/7b207d72-fb44-4678-9c84-ecfd15374a78" />

 
diff file1 file2
## OUTPUT
<img width="312" height="228" alt="image" src="https://github.com/user-attachments/assets/16e47448-215d-4495-bd22-e9d19fbc805a" />


#Filters

### Create the following files file11, file22 as follows:

cat > file11
```
Hello world
This is my world
^d
```
cat > file22
```
1001 | Ram | 10000 | HR
1002 | tom |  5000 | Admin
1003 | Joe |  7000 | Developer
^d
```


cut -c1-3 file11
## OUTPUT

<img width="295" height="102" alt="image" src="https://github.com/user-attachments/assets/33719069-db69-41f7-8374-1dd730f3b0c4" />



cut -d "|" -f 1 file22
## OUTPUT
<img width="279" height="114" alt="image" src="https://github.com/user-attachments/assets/7a4891f4-4de1-4b07-b800-67386352faf2" />



cut -d "|" -f 2 file22
## OUTPUT

<img width="279" height="119" alt="image" src="https://github.com/user-attachments/assets/7818033e-113e-4178-89a7-145b85ed14b4" />

cat < newfile 
```
Hello world
hello world
^d
````
cat > newfile 
Hello world
hello world
 
grep Hello newfile 
## OUTPUT

<img width="309" height="62" alt="image" src="https://github.com/user-attachments/assets/507176de-a5fe-48df-8251-a04658fd05c7" />


grep hello newfile 
## OUTPUT
<img width="279" height="44" alt="image" src="https://github.com/user-attachments/assets/9e885c8d-1562-4ab7-8758-0dc44c4d16c2" />




grep -v hello newfile 
## OUTPUT

<img width="271" height="78" alt="image" src="https://github.com/user-attachments/assets/9bbf1763-8e67-42c2-a877-1d86d60420e0" />


cat newfile | grep -i "hello"
## OUTPUT

<img width="354" height="63" alt="image" src="https://github.com/user-attachments/assets/5f53ccae-6e25-4fb1-a997-3f4f46b717ff" />



cat newfile | grep -i -c "hello"
## OUTPUT

<img width="358" height="66" alt="image" src="https://github.com/user-attachments/assets/8f769fc8-3b8f-42cf-8c61-a4d1ee514110" />



grep -R ubuntu /etc
## OUTPUT

<img width="442" height="399" alt="image" src="https://github.com/user-attachments/assets/25d3416d-6bbb-47bc-aaee-60a59c6f8ffd" />


grep -w -n world newfile   
## OUTPUT

<img width="289" height="81" alt="image" src="https://github.com/user-attachments/assets/754b410e-ed5c-484a-9ecd-d9c4c94cd70c" />

cat < newfile 
```
Hello world
hello world
Linux is world number 1
Unix is predecessor
Linux is best in this World
^d
```

cat > newfile
```
Hello world
hello world
Linux is world number 1
Unix is predecessor
Linux is best in this World
^d
 ```
egrep -w 'Hello|hello' newfile 
## OUTPUT

<img width="314" height="94" alt="image" src="https://github.com/user-attachments/assets/85f0f47f-0be9-48ba-a625-8a2e849d7ba6" />


egrep -w '(H|h)ello' newfile 
## OUTPUT

<img width="292" height="80" alt="image" src="https://github.com/user-attachments/assets/fd40200e-a6a0-44b0-8224-d6ec68ea013b" />


egrep -w '(H|h)ell[a-z]' newfile 
## OUTPUT
<img width="314" height="106" alt="image" src="https://github.com/user-attachments/assets/3324abe9-a9f4-45d6-884b-171aaa84a903" />




egrep '(^hello)' newfile 
## OUTPUT

<img width="306" height="59" alt="image" src="https://github.com/user-attachments/assets/fd9a8e34-687c-439e-9588-13225cd1b10e" />


egrep '(world$)' newfile 
## OUTPUT

<img width="266" height="79" alt="image" src="https://github.com/user-attachments/assets/2de76a3e-bae8-440a-82d3-4b65f08920ff" />


egrep '(World$)' newfile 
## OUTPUT

<img width="294" height="60" alt="image" src="https://github.com/user-attachments/assets/d0bdef8e-a76a-4a3a-ba87-0567624b1482" />

egrep '((W|w)orld$)' newfile 
## OUTPUT
<img width="282" height="100" alt="image" src="https://github.com/user-attachments/assets/a4ea4332-1cfb-4fbc-9906-0c01f5e830b6" />



egrep '[1-9]' newfile 
## OUTPUT
<img width="288" height="63" alt="image" src="https://github.com/user-attachments/assets/1371a828-bcf0-461e-86b8-9d24f43dcf3a" />



egrep 'Linux.*world' newfile 
## OUTPUT
<img width="287" height="61" alt="image" src="https://github.com/user-attachments/assets/6bbc0bb5-529b-4020-ae70-f853ae9eb88b" />


egrep 'Linux.*World' newfile 
## OUTPUT

<img width="286" height="63" alt="image" src="https://github.com/user-attachments/assets/7e1b35a1-5562-4993-be96-3fbcd6b8e7fc" />

egrep l{2} newfile
## OUTPUT

<img width="270" height="82" alt="image" src="https://github.com/user-attachments/assets/10889e6d-1597-4431-8f4a-e6dc605416df" />


egrep 's{1,2}' newfile
## OUTPUT 
<img width="263" height="100" alt="image" src="https://github.com/user-attachments/assets/479bb6ed-f586-4e7b-bd35-73ec46c7abae" />


cat > file23
```
1001 | Ram | 10000 | HR
1001 | Ram | 10000 | HR
1002 | tom |  5000 | Admin
1003 | Joe |  7000 | Developer
1005 | Sam |  5000 | HR
1004 | Sit |  7000 | Dev
1003 | Joe |  7000 | Developer
1001 | Ram | 10000 | HR
^d
```


sed -n -e '3p' file23
## OUTPUT
<img width="299" height="64" alt="image" src="https://github.com/user-attachments/assets/9adbb6b4-00d5-4737-9622-919bd8356b62" />



sed -n -e '$p' file23
## OUTPUT


<img width="284" height="66" alt="image" src="https://github.com/user-attachments/assets/ef6b076a-1b3b-484b-a292-caa8fc4cc6d4" />

sed  -e 's/Ram/Sita/' file23
## OUTPUT

<img width="347" height="219" alt="image" src="https://github.com/user-attachments/assets/5fe7e7c5-1da8-4587-84a7-c69b47c1ccf1" />


sed  -e '2s/Ram/Sita/' file23
## OUTPUT

<img width="299" height="207" alt="image" src="https://github.com/user-attachments/assets/1f6ef25e-8e80-46b5-ba25-fa223de4a957" />


sed  '/tom/s/5000/6000/' file23
## OUTPUT
<img width="349" height="219" alt="image" src="https://github.com/user-attachments/assets/4ccbedf8-1d5d-49eb-aa13-09a2462fe903" />



sed -n -e '1,5p' file23
## OUTPUT


<img width="313" height="139" alt="image" src="https://github.com/user-attachments/assets/3da44eb5-8e64-466b-be32-989a248e9240" />

sed -n -e '2,/Joe/p' file23
## OUTPUT
<img width="311" height="102" alt="image" src="https://github.com/user-attachments/assets/f61ed0c6-da22-4291-bf9a-ce5e1d7fa1ed" />




sed -n -e '/tom/,/Joe/p' file23
## OUTPUT
<img width="339" height="80" alt="image" src="https://github.com/user-attachments/assets/f0112733-e863-423a-be8e-ade7ab58aa64" />



seq 10 
## OUTPUT

<img width="330" height="236" alt="image" src="https://github.com/user-attachments/assets/e5267624-7ac7-4fe7-a5c5-d1da428d242c" />


seq 10 | sed -n '4,6p'
## OUTPUT
<img width="290" height="101" alt="image" src="https://github.com/user-attachments/assets/f9e473ec-e42a-4b8e-80a0-1a6ce0533cfc" />



seq 10 | sed -n '2,~4p'
## OUTPUT

<img width="278" height="122" alt="image" src="https://github.com/user-attachments/assets/91966c23-39cc-4f3b-9b74-3bd1a365062c" />


seq 3 | sed '2a hello'
## OUTPUT

<img width="274" height="125" alt="image" src="https://github.com/user-attachments/assets/a6ee3260-3ffc-4c75-95ca-1ae9fb8e97a1" />


seq 2 | sed '2i hello'
## OUTPUT
<img width="277" height="98" alt="image" src="https://github.com/user-attachments/assets/55c9208a-82f9-46be-961a-deefde959abb" />


seq 10 | sed '2,9c hello'
## OUTPUT
<img width="303" height="90" alt="image" src="https://github.com/user-attachments/assets/281be27c-49f7-4877-ae40-37b160e1a6d8" />


sed -n '2,4{s/^/$/;p}' file23
## OUTPUT
<img width="311" height="93" alt="image" src="https://github.com/user-attachments/assets/a9afb00d-aa88-44b1-96f8-405770f9c97a" />



sed -n '2,4{s/$/*/;p}' file23
<img width="310" height="106" alt="image" src="https://github.com/user-attachments/assets/1fdbf611-59ab-4ce2-a026-4bebfcf1e444" />


#Sorting File content
cat > file21
```
1001 | Ram | 10000 | HR
1002 | tom |  5000 | Admin
1003 | Joe |  7000 | Developer
1005 | Sam |  5000 | HR
1004 | Sit |  7000 | Dev
``` 
sort file21
## OUTPUT
<img width="546" height="73" alt="image" src="https://github.com/user-attachments/assets/5e435ec2-2d17-477f-8db6-9c678c47e89d" />


cat > file22
```
1001 | Ram | 10000 | HR
1001 | Ram | 10000 | HR
1002 | tom |  5000 | Admin
1003 | Joe |  7000 | Developer
1005 | Sam |  5000 | HR
1004 | Sit |  7000 | Dev
``` 
uniq file22
## OUTPUT

<img width="572" height="157" alt="image" src="https://github.com/user-attachments/assets/4bcb8d84-0d56-434b-af66-7a9de2b9e407" />


#Using tr command

cat file23 | tr [:lower:] [:upper:]
 ## OUTPUT
<img width="555" height="274" alt="image" src="https://github.com/user-attachments/assets/fc1e3f7e-af6a-489a-a4da-ad76d66c7f59" />

cat < urllist.txt
```
www. yahoo. com
www. google. com
www. mrcet.... com
^d
 ```
cat > urllist.txt
```
www. yahoo. com
www. google. com
www. mrcet.... com
 ```
cat urllist.txt | tr -d ' '
 ## OUTPUT

<img width="521" height="135" alt="image" src="https://github.com/user-attachments/assets/ce602d70-a67e-4c5b-b288-608735c88599" />

 
cat urllist.txt | tr -d ' ' | tr -s '.'
## OUTPUT
<img width="544" height="121" alt="image" src="https://github.com/user-attachments/assets/11a43597-5889-46ae-9357-c7a002c7695e" />



#Backup commands
tar -cvf backup.tar *
## OUTPUT
<img width="798" height="568" alt="image" src="https://github.com/user-attachments/assets/64eea5e3-5d20-46e8-88d5-4dcc0037ee69" />


mkdir backupdir
 
mv backup.tar backupdir

cd backupdir
 
tar -tvf backup.tar
## OUTPUT
<img width="793" height="605" alt="image" src="https://github.com/user-attachments/assets/92f14d45-83ed-48a5-b133-ae749a2e78b0" />


tar -xvf backup.tar
## OUTPUT
<img width="784" height="565" alt="image" src="https://github.com/user-attachments/assets/b7998f99-d7fe-4f3e-821b-65926a19be38" />

gzip backup.tar

ls .gz
## OUTPUT
 
gunzip backup.tar.gz
## OUTPUT

 
# Shell Script
```
echo '#!/bin/sh' > my-script.sh
echo 'echo Hello World‘; exit 0 >> my-script.sh
```
chmod 755 my-script.sh
./my-script.sh
## OUTPUT

 
cat << stop > herecheck.txt
```
hello in this world
i cant stop
for this non stop movement
stop
```

cat herecheck.txt
## OUTPUT
<img width="419" height="125" alt="image" src="https://github.com/user-attachments/assets/b2543976-b7d0-4400-a1c1-5887022876a6" />


cat < scriptest.sh 
```bash
\#!/bin/sh
echo “File name is $0 ”
echo "File name is " `basename $0`
echo “First arg. is ” $1
echo “Second arg. is ” $2
echo “Third arg. is ” $3
echo “Fourth arg. is ” $4
echo 'The $@ is ' $@
echo 'The $\# is ' $1#
echo 'The $$ is ' $$
ps
^d
 ```

cat scriptest.sh 
```bash
\#!/bin/sh
echo “File name is $0 ”
echo "File name is " `basename $0`
echo “First arg. is ” $1
echo “Second arg. is ” $2
echo “Third arg. is ” $3
echo “Fourth arg. is ” $4
echo 'The $@ is ' $@
echo 'The $\# is ' $\#
echo 'The $$ is ' $$
ps
```
 
chmod 777 scriptest.sh
 
./scriptest.sh 1 2 3

## OUTPUT

 
ls file1
## OUTPUT
<img width="548" height="72" alt="image" src="https://github.com/user-attachments/assets/3378e603-935e-4eea-9ddb-56b4ba3ff46b" />

echo $?
## OUTPUT 
./one
bash: ./one: Permission denied
 <img width="423" height="76" alt="image" src="https://github.com/user-attachments/assets/9df1f6ac-fa78-41e1-b511-f0bddc16c21b" />

echo $?
## OUTPUT 
 <img width="423" height="76" alt="image" src="https://github.com/user-attachments/assets/380547dd-4669-45c6-b96f-f650629f1641" />

abcd
 
echo $?
 ## OUTPUT
<img width="423" height="76" alt="image" src="https://github.com/user-attachments/assets/2312ecef-96e7-4542-8427-1be9c724757e" />


 
# mis-using string comparisons

cat < strcomp.sh 
```bash
\#!/bin/bash
val1=baseball
val2=hockey
if [ $val1 \> $val2 ]
then
echo "$val1 is greater than $val2"
else
echo "$val1 is less than $val2"
fi
^d
```

cat strcomp.sh 
```bash
\#!/bin/bash
val1=baseball
val2=hockey
if [ $val1 \> $val2 ]
then
echo "$val1 is greater than $val2"
else
echo "$val1 is less than $val2"
fi
```
##OUTPUT
<img width="404" height="296" alt="image" src="https://github.com/user-attachments/assets/12319ad2-0495-450e-8f48-fd57d1fd8c0e" />



chmod 755 strcomp.sh
 
./strcomp.sh 
## OUTPUT


# check file ownership
cat < psswdperm.sh 
```bash
\#!/bin/bash
if [ -O /etc/passwd ]
then
echo “You are the owner of the /etc/passwd file”
else
echo “Sorry, you are not the owner of the /etc/passwd file”
fi
^d
```

cat psswdperm.sh 
```bash
/#!/bin/bash
if [ -O /etc/passwd ]
then
echo “You are the owner of the /etc/passwd file”
else
echo “Sorry, you are not the owner of the /etc/passwd file”
fi
 ```
./psswdperm.sh
## OUTPUT
<img width="462" height="71" alt="image" src="https://github.com/user-attachments/assets/08bca437-1679-4772-b49b-47629758ac0e" />

# check if with file location
cat>ifnested.sh 
```bash
\#!/bin/bash
if [ -e $HOME ]
then
echo “$HOME The object exists, is it a file?”
if [ -f $HOME ]
then
echo “Yes,$HOME it is a file!”
else
echo “No,$HOME it is not a file!”
if [ -f $HOME/.bash_history ]
then
echo “But $HOME/.bash_history is a file!”
fi
fi
else
echo “Sorry, the object does not exist”
fi
^d
```
cat ifnested.sh 
```
\#!/bin/bash
if [ -e $HOME ]
then
echo “$HOME The object exists, is it a file?”
if [ -f $HOME ]
then
echo “Yes,$HOME it is a file!”
else
echo “No,$HOME it is not a file!”
if [ -f $HOME/.bash_history ]
then
echo “But $HOME/.bash_history is a file!”
fi
fi
else
echo “Sorry, the object does not exist”
fi
```

./ifnested.sh 
## OUTPUT

<img width="539" height="502" alt="image" src="https://github.com/user-attachments/assets/7c6d6762-d273-4cc3-9989-b36e310b1480" />


# using numeric test comparisons
cat > iftest.sh 
```bash
\#!/bin/bash
val1=10
val2=11
if [ $val1 -gt 5 ]
then
echo “The test value $val1 is greater than 5”
fi
if [ $val1 -eq $val2 ]
then
echo “The values are equal”
else
echo “The values are different”
fi
^d
```


cat iftest.sh 
```bash
\#!/bin/bash
val1=10
val2=11
if [ $val1 -gt 5 ]
then
echo “The test value $val1 is greater than 5”
fi
if [ $val1 -eq $val2 ]
then
echo “The values are equal”
else
echo “The values are different”
fi
```

$ chmod 755 iftest.sh
 
$ ./iftest.sh 
## OUTPUT
<img width="611" height="397" alt="image" src="https://github.com/user-attachments/assets/1c3b6fa1-1cc9-4725-8698-e279ec07284a" />

# check if a file
cat > ifnested.sh 
```bash
\#!/bin/bash
if [ -e $HOME ]
then
echo “$HOME The object exists, is it a file?”
if [ -f $HOME ]
then
echo “Yes,$HOME it is a file!”
else
echo “No,$HOME it is not a file!”
if [ -f $HOME/.bash_history ]
then
echo “But $HOME/.bash_history is a file!”
fi
fi
else
echo “Sorry, the object does not exist”
fi
^d
```

cat ifnested.sh 
```bash
\#!/bin/bash
if [ -e $HOME ]
then
echo “$HOME The object exists, is it a file?”
if [ -f $HOME ]
then
echo “Yes,$HOME it is a file!”
else
echo “No,$HOME it is not a file!”
if [ -f $HOME/.bash_history ]
then
echo “But $HOME/.bash_history is a file!”
fi
fi
else
echo “Sorry, the object does not exist”
fi
```

$ chmod 755 ifnested.sh
 
$ ./ifnested.sh 
## OUTPUT
<img width="602" height="497" alt="image" src="https://github.com/user-attachments/assets/5ae57bec-a0c2-4b23-a9f7-d1c001a6963c" />

# looking for a possible value using elif
cat elifcheck.sh 
```bash
\#!/bin/bash
if [ $USER = Ram ]
then
echo "Welcome $USER"
echo "Please enjoy your visit"
elif [ $USER = Rahim ]
then
echo "Welcome $USER"
echo "Please enjoy your visit"
elif [ $USER = Robert ]
then
echo "Special testing account"
elif [ $USER = gganesh ]
then
echo "$USER, Do not forget to logout when you're done"
else
echo "Sorry, you are not allowed here"
fi
```

$ chmod 755 elifcheck.sh
 
$ ./elifcheck.sh 
## OUTPUT
<img width="485" height="65" alt="image" src="https://github.com/user-attachments/assets/3ca17e9d-3c74-4e66-8d1d-9e477c927ac2" />


# testing compound comparisons
cat> ifcompound.sh 
```bash
\#!/bin/bash
if [ -d $HOME ] && [ -w $HOME ]
then
echo "The file exists and you can write to it"
else
echo "I cannot write to the file"
fi
```
$ chmod 755 ifcompound.sh
$ ./ifcompound.sh 
## OUTPUT
<img width="510" height="65" alt="image" src="https://github.com/user-attachments/assets/6d9161b8-226a-410c-abaa-356d32ea500e" />

# using the case command
cat >casecheck.sh 
```bash
case $USER in
Ram | Robert)
echo "Welcome, $USER"
echo "Please enjoy your visit";;
Rahim)
echo "Special testing account";;
gganesh)
echo "$USER, Do not forget to log off when you're done";;
*)
echo "Sorry, you are not allowed here";;
esac
```
$ chmod 755 casecheck.sh 
 
$ ./casecheck.sh 
 <img width="503" height="72" alt="image" src="https://github.com/user-attachments/assets/4d436f3a-a832-443c-a08e-27a8903f8bb3" />

cat > whiletest
```bash
#!/bin/bash
#while command test
var1=10
while [ $var1 -gt 0 ]
do
echo $var1
var1=$[ $var1 - 1 ]
done
```
$ chmod 755 whiletest.sh
 
$ ./whiletest.sh
 
 <img width="494" height="232" alt="image" src="https://github.com/user-attachments/assets/ad107e64-6c96-42f4-9534-652a7a797818" />

cat untiltest.sh 
```bash
\#using the until command
var1=100
until [ $var1 -eq 0 ]
do
echo $var1
var1=$[ $var1 - 25 ]
done
``` 
$ chmod 755 untiltest.sh
 
 <img width="516" height="133" alt="image" src="https://github.com/user-attachments/assets/cdef7dae-9933-4afb-894e-5d217925c724" />

 
cat forin1.sh 
```bash
\#!/bin/bash
\#basic for command
for test in Alabama Alaska Arizona Arkansas California Colorado
do
echo The next state is $test
done
 ```
 
$ chmod 755 forin1.sh
 <img width="510" height="179" alt="image" src="https://github.com/user-attachments/assets/167874b0-3e08-4815-a8ae-b810276effe6" />

 
cat forin2.sh 
```bash
\#!/bin/bash
\# another example of how not to use the for command
for test in I don't know if this'll work
do
echo “word:$test”
done
 ```
 
$ chmod 755 forin2.sh
 <img width="490" height="121" alt="image" src="https://github.com/user-attachments/assets/1414a657-f933-4982-8273-a756a051c9e6" />

cat forin2.sh 
```bash
\#!/bin/bash
\# another example of how not to use the for command
for test in I don't know if this'll work
do
echo “word:$test”
done
```
$ chmod 755 forin2.sh
 
$ ./forin2.sh 
 
cat forin3.sh 
```bash
\#!/bin/bash
\# another example of how not to use the for command
for test in I don\'t know if "this'll" work
do
echo "word:$test"
done
```
$ ./forin3.sh 
 
cat forin1.sh 
```bash
#!/bin/bash
# basic for command
for test in Alabama Alaska Arizona Arkansas California Colorado
do
echo The next state is $test
done
```
$ chmod 755 forin1.sh

## OUTPUT
<img width="531" height="161" alt="image" src="https://github.com/user-attachments/assets/b4f9d843-9585-4c37-9277-595f1d0b28cd" />

cat forinfile.sh 
```bash
#!/bin/bash
# reading values from a file
file="cities"
for state in `cat $file`
do
echo "Visit beautiful $file“
done
```
$ chmod 777 forinfile.sh
$ cat cities
Hyderabad
Alampur
Basara
Warangal
Adilabad
Bhadrachalam
Khammam

## OUTPUT

<img width="528" height="273" alt="image" src="https://github.com/user-attachments/assets/9e47666f-538a-42d5-876d-ce64c0816d7b" />

cat forctype.sh 
```bash
#!/bin/bash
# testing the C-style for loop
for (( i=1; i <= 5; i++ ))
do
echo "The value of i is $i"
done
````
$ chmod 755 forctype.sh
$ ./forctype.sh 
## OUTPUT
<img width="491" height="141" alt="image" src="https://github.com/user-attachments/assets/2fe25060-7d9a-4b71-9a12-fe0e4b932e8f" />

cat forctype1.sh 
```bash
#!/bin/bash
# multiple variables
for (( a=1, b=5; a <= 5; a++, b-- ))
do
echo "$a - $b"
done
```
$ chmod 755 forctype.sh
$ ./forctype1.sh 
## OUTPUT
<img width="503" height="132" alt="image" src="https://github.com/user-attachments/assets/8e4812a1-6144-40d1-a941-27a244172f6e" />

cat fornested1.sh 
```bash
#!/bin/bash
# nesting for loops
for (( a = 1; a <= 3; a++ ))
do
echo "Starting loop $a:"
for (( b = 1; b <= 3; b++ ))
do
echo " Inside loop: $b"
done
done
```
$ chmod 755 fornested1.sh
 
$ ./fornested1.sh 
 ## OUTPUT
<img width="536" height="268" alt="image" src="https://github.com/user-attachments/assets/6f703a4f-d379-4fc8-b820-d98d804acfee" />

 
cat forbreak.sh 
```bash
#!/bin/bash
# breaking out of a for loop
for var1 in 1 2 3 4 5
do
if [ $var1 -eq 3 ]
then
break
fi
echo "Iteration number: $var1"
done
echo "The for loop is completed“
```
## OUTPUT
<img width="475" height="101" alt="image" src="https://github.com/user-attachments/assets/572159f4-1d2f-42fd-8d42-8e166aff14ab" />

$ chmod 755 forbreak.sh
 
$ ./forbreak.sh 
 
cat forbreak.sh 
```bash
#!/bin/bash
# breaking out of a for loop
for var1 in 1 2 3 4 5
do
if [ $var1 -eq 3 ]
then
continue
fi
echo "Iteration number: $var1"
done
echo "The for loop is completed“
```

 
$ chmod 755 forcontinue.sh
 
$ ./forcontinue.sh 
## OUTPUT
 <img width="491" height="136" alt="image" src="https://github.com/user-attachments/assets/991d0df3-8783-4517-8f5c-78beb798517e" />

cat exread.sh 
```bash
#!/bin/bash
# testing the read command
echo -n "Enter your name: "
read name
echo "Hello $name, welcome to my program. "
 ```
 
$ chmod 755 exread.sh 
 
$ ./exread.sh 
## OUTPUT


 cat exread1.sh
```bash
#!/bin/bash
# testing the read command
read -p "Enter your name: " name
echo "Hello $name, welcome to my program. “
``` 
$ chmod 755 exread1.sh 

## OUTPUT



$ ./exread1.sh 
 
cat funcex.sh
```bash
#!/bin/bash
# trying to access script parameters inside a function
function func {
echo $[ $1 * $2 ]
}
if [ $# -eq 2 ]
then
value=`func $1 $2`
echo "The result is $value"
else
echo "Usage: badtest1 a b"
fi
```
## OUTPUT
 ./funcex.sh 
<img width="475" height="55" alt="image" src="https://github.com/user-attachments/assets/7ab4c74e-0bdd-4a88-af13-113587646eff" />

 
 ./funcex.sh 1 2

 <img width="442" height="47" alt="image" src="https://github.com/user-attachments/assets/dbfad216-191d-4e52-af12-c488782bc429" />

cat argshift.sh
```bash
#!/bin/bash 
 while (( "$#" )); do 
  echo $1 
  shift 
done
```
$ chmod 777 argshift.sh

## OUTPUT
$ ./argshift.sh 1 2 3
 <img width="462" height="99" alt="image" src="https://github.com/user-attachments/assets/917e600c-c445-4523-b35e-8079bfac6750" />

 cat argshift1.sh
```bash
 #/bin/bash 
 # store arguments in a special array 
args=("$@") 
# get number of elements 
ELEMENTS=${#args[@]} 
 # echo each element in array  
# for loop 
for (( i=0;i<$ELEMENTS;i++)); do 
    echo ${args[${i}]} 
done
```
$ chmod 777 argshift.sh
## OUTPUT
$ ./argshift.sh 1 2 3
 <img width="507" height="100" alt="image" src="https://github.com/user-attachments/assets/b79668f3-33ac-425b-a225-fed9ef490093" />

cat argshift.sh
```bash
#!/bin/bash 
set -x 
while (( "$#" )); do 
  echo $1 
  shift 
done
set +x
```
## OUTPUT
 ./argshift.sh 1 2 3
 <img width="509" height="311" alt="image" src="https://github.com/user-attachments/assets/0d794171-1fa8-4547-b323-26124e4159ca" />

 
cat > nc.awk
```bash
BEGIN{}
{
print len=length($0),"\t",$0 
wordcount+=NF
chrcnt+=len
}
END {
print "total characters",chrcnt 
print "Number of Lines are",NR
print "No of Words count:",wordcount
}
 ```
cat>data.dat
```bash
bcdfghj
abcdfghj
bcdfghj
ebcdfghj
bcdfghj
ibcdfghj
bcdfghj
obcdfghj
bcdfghj
ubcdfghj
```
awk -f nc.awk data.dat
## OUTPUT 
 <img width="473" height="275" alt="image" src="https://github.com/user-attachments/assets/8f2de537-a2ba-415e-b5c8-3ecee1ef7a63" />

cat > palindrome.sh
```bash
#num=545
echo "Enter the number"
read num
s=0
rev=""
temp=$num
while [ $num -gt 0 ]
do
	# Get Remainder
	s=$(( $num % 10 ))
	# Get next digit
	num=$(( $num / 10 ))
	# Store previous number and
	# current digit in reverse
	rev=$( echo ${rev}${s} )
done
if [ $temp -eq $rev ];
then
	echo "Number is palindrome"
else
	echo "Number is NOT palindrome"
fi
```
## OUTPUT 
<img width="523" height="290" alt="image" src="https://github.com/user-attachments/assets/b69ea479-46c9-4c6a-b50d-6ce4f55bcaf2" />


# RESULT:
The Commands are executed successfully.
