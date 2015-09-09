#### source

Execute Shell Script Using `. ./` (dot space dot slash)  
While executing the shell script using "dot space dot slash", as shown below, **it will execute the script in the current shell without forking a sub shell**. For example, `. ./setup.sh` or `. $HOME/setup.sh`

#### [Subshell](http://www.tldp.org/LDP/abs/html/subshells.html)

`(cd ~ && other commands)`
> A subshell is a child process launched by a shell (or shell script).

#### [Arrays](http://www.tldp.org/LDP/abs/html/arrays.html)

``` bash
bash-3.2$ array=(one two three)
bash-3.2$ echo ${array[@]}
one two three
bash-3.2$ echo ${array[2]}
three
bash-3.2$ echo ${#array[@]}
3
bash-3.2$ array[3]=four
bash-3.2$ echo ${array[*]}
one two three four
```

#### others

`cat /etc/release` 查看系统