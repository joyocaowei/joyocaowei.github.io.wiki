#### Meaning of AutoSys status

|STATUS|AUTOSTATUS|Meaning     |
| ---- |:--------:| ----------:|
|RU    |RUNNING   |Running     |
|ST    |STARTING  |Starting    |
|SU    |SUCCESS   |Success     |
|FA    |FAILURE   |Failure     |
|TE    |TERMINATED|Terminated  |
|OI    |ON_ICE    |On Ice      |
|IN    |INACTIVE  |Inactive    |
|AC    |ACTIVATED |Activated   |
|RE    |RESTART   |Restart     |
|OH    |ON_HOLD   |On Hold     |
|QW    |QUE_WAIT  |Queue Wait  |
|RD    |Refresh   |Dependencies|
|RF    |Refresh   |Filewatcher |

#### One line command in autosys command attribute
In autosys job, command attribute just one line command. If you want to execute many commands in one line, you can set the value as: `command: ksh 'mkdir -p /home/caowei/work; cd /home/caowei/work; touch test1.txt test2.txt'`

#### Reference
[AutoSys Cheatsheet](http://supportconnectw.ca.com/public/autosys/infodocs/autosys_cheatsheet.asp)
