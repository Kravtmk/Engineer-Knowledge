
# Bandit 0 → 1
cat readme

# Bandit 1 → 2
cat ./-

# Bandit 2 → 3
cat ./--spaces\ in\ this\ filename--

# Bandit 3 → 4
cat inhere/...Hiding-From-You

# Bandit 4 → 5
file inhere/*
cat inhere/-file07

# Bandit 5 → 6
find inhere -type f -size 1033c ! -executable

# Bandit 6 → 7
find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null

# Bandit 7 → 8
grep "millionth" data.txt

# Bandit 8 → 9
sort data.txt | uniq -u

# Bandit 9 → 10
strings data.txt | grep "=========="

# Bandit 10 → 11
base64 -d data.txt

# Bandit 11 → 12

bandit11@bandit:~$ cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
The password is GROozWPO8QyN0mGrjUkID0WCYkZiQxrN

# Bandit 12 → 13
ssh bandit12@bandit.labs.overthewire.org -p 2220
The password is GROozWPO8QyN0mGrjUkID0WCYkZiQxrN
mktemp -d
cp ~/data.txt /tmp/tmp.ybqFAu8SBT
file /tmp/tmp.ybqFAu8SBT/data.txt 
head /tmp/tmp.ybqFAu8SBT/data.txt 
cd /tmp/tmp.ybqFAu8SBT/
xxd -r data.txt > data.bin
file data.bin
mv data.bin data.gz
gunzip data.gz 
bunzip2 -d data.out
file data.out
mv data.out data.gz
gunzip data.gz
tar -tf data
tar -xf data
The password is qQYQiHOBPR8zR61qxYqX45quvihF2uzk

# Bandit 13 → 14
scp -P 2220 bandit13@bandit.labs.overthewire.org:~/sshkey.private ~/.ssh

# Bandit 14 → 15
ssh -i sshkey.private bandit14@bandit.labs.overthewire.org -p 2220
bandit14@bandit:~$ cat /etc/bandit_pass/bandit14
aaWecNkG4FhxJQxz07uiwzVP6bJiYS65
bandit14@bandit:~$ nc 127.0.0.1 30000
aaWecNkG4FhxJQxz07uiwzVP6bJiYS65
Correct!
pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7

# Bandit 15 → 16
ssh -i sshkey.private bandit15@bandit.labs.overthewire.org -p 2220
pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7
