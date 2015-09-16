#### 网络资源

[10 Easy Steps to a Complete Understanding of SQL](http://tech.pro/tutorial/1555/10-easy-steps-to-a-complete-understanding-of-sql)
>中文翻译: [十步完全理解SQL](http://blog.jobbole.com/55086/)



#### 工作总结

to_date的使用: `select to_date(to_char(sysdate,'yyyy-mm-dd'),'yyyy-mm-dd') from dual;`, 这是从灵活性和可移植性考虑的，如果to_date中的第一个参数本身就是string的话，那就直接`select to_date('2015-02-12','yyyy-mm-dd') from dual;`

[Using Optimizer Hints](https://docs.oracle.com/cd/E11882_01/server.112/e41573/hintsref.htm)

[Fix ORA-01654 unable to extend index in tablespace](http://laurenthinoul.com/how-to-fix-ora-01654-unable-to-extend-index-in-tablespace/)