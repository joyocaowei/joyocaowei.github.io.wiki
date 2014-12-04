#### Filter stage where clause

Supported Boolean expressions and operators

The following list summarizes the Boolean expressions that are supported. In the list, BOOLEAN denotes any Boolean expression.

- true
- false
- six comparison operators: =, <>, <, >, <=, >=
- is null
- is not null
- like 'abc' (the second operand must be a regular expression)
- between (for example, A between B and C is equivalent to B <= A and A> = C)
- not BOOLEAN
- BOOLEAN is true
- BOOLEAN is false
- BOOLEAN is not true
- BOOLEAN is not false

Any of these can be combined using AND or OR.

#### isvalid function   
IsValid("decimal[10,4]",input.col)  
input.col是一个varchar类型的值，如果它不是一个decimal，那么上面的函数返回0，否则函数返回1.  
若input.col为"ad c", 那么IsValid("decimal[10,4]","ad c")为0;  
若input.col为"1253.123", 那么IsValid("decimal[10,4]",input.col)为1，然后使用StringToDecimal (input.col), 得到值为1253.1230

#### CHANGE CAPTURE Stage in Datastage

参考文章：http://www.databaseetl.com/change-capture-stage-datastage/

#### Datastage Transformer
##### STRING FUNCTIONS in Transformer
- Dcount

  >This functions returnscount of delimited fields in the string.  
  >Example: If the given string is ‘john, ron, harry, rowling’ then this function will give count 3 for delimiter ‘,’ as shown below.  
  >Dcount(link_name,’,’) =3

reference: http://www.databaseetl.com/datastage-string-functions-in-transformer/
  
