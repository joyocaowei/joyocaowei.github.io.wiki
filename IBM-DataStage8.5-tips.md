#### Summary
[InfoSphere DataStage V8.5 的新特性](http://www.ibm.com/developerworks/cn/data/library/techarticle/dm-1107lul/)

[Commands for controlling InfoSphere DataStage jobs](http://www-01.ibm.com/support/knowledgecenter/SSZJPZ_8.5.0/com.ibm.swg.im.iis.ds.cliapi.ref.doc/topics/r_dsvjbref_Commands_for_Controlling_WebSphere_DataStage_Jobs.html)

#### dsjob

- `dsjob -jobinfo [useid] project job|job_id`

- `dsjob -logdetail [useid] project job|job_id entry`

- `dsjob -report [useid] project job|jobid [report_type]`

 >report_type可以是BASIC, DETAIL, XML(一般使用DETAIL)


#### Filter stage where clause

Supported Boolean expressions and operators

The following list summarizes the Boolean expressions that are supported. In the list, BOOLEAN denotes any Boolean expression.

- true
- false
- six comparison operators: =, <>, <, >, <=, >=
- is null
- is not null
- **like 'abc' (the second operand must be a regular expression)**
- between (for example, A between B and C is equivalent to B <= A and A> = C)
- not BOOLEAN
- BOOLEAN is true
- BOOLEAN is false
- BOOLEAN is not true
- BOOLEAN is not false

Any of these can be combined using AND or OR.

#### CHANGE CAPTURE Stage in Datastage

参考文章：http://www.databaseetl.com/change-capture-stage-datastage/

#### Datastage Transformer
- @ITERATION
  >Transformer Iteration is only included in Datastage 8.5 and higher versions.  
  >一个关于@ITERATION的例子: [Unleashing the Power in DataStage 8.5 - #1: Looping Transformer](https://www-304.ibm.com/connections/blogs/infosphere/entry/unlocking_the_power_in_datastage_8_5_1_looping_transformer65?lang=en_us)

- Dcount

  >This functions returns count of delimited fields in the string.  
  >Example: If the given string is ‘john,ron,harry,rowling’ then this function will give count 4 for delimiter ‘,’ as shown below.  
  >Dcount(link_name,’,’) = 4

- Isvalid function   
  >IsValid("decimal[10,4]",input.col)  
  >input.col是一个varchar类型的值，如果它不是一个decimal，那么上面的函数返回0，否则函数返回1.  
  >若input.col为"ad c", 那么IsValid("decimal[10,4]","ad c")为0;  
  >若input.col为"1253.123", 那么IsValid("decimal[10,4]",input.col)为1  
  >然后使用StringToDecimal (input.col), 得到值为1253.1230

reference: http://www.databaseetl.com/datastage-string-functions-in-transformer/

#### [Using a loop in a sequence](http://www-01.ibm.com/support/knowledgecenter/SSZJPZ_8.5.0/com.ibm.swg.im.iis.ds.design.doc/topics/r_ddesref_Examples_of_Using_Loop_Stages.html)

#### [XSLT in datastage8.5](http://www-01.ibm.com/support/knowledgecenter/SSZJPZ_8.5.0/com.ibm.swg.im.iis.ds.pack.xml.doc/topics/r_pack_xmldesigner_Sample_XSLT_Stylesheet.html)

```
<?xml version="1.0" ?> 
<customers> 
   <customer id="1" name="Acme, Inc."> 
      <orders> 
         <order order_no="1"> 
            <items> 
               <item item_no="1" quantity="10" />  
               <item item_no="2" quantity="2" />  
               <item item_no="3" quantity="1" />  
            </items> 
         </order> 
         <order order_no="2"> 
            <items> 
               <item item_no="123" quantity="2" />  
               <item item_no="123" quantity="2" />  
               <item item_no="321" quantity="3" />  
            </items> 
         </order> 
      </orders> 
      <addresses> 
         <address street="192 Prospect St" city="Auburn" state="MA" zip="01501" />  
         <address street="50 Washington St" city="Westborough" state="MA" zip="01581" />  
      </addresses> 
   </customer> 
   <customer id="2" name="Bubba Gump Shrimp Co, Inc."> 
      <orders> 
         <order order_no="3"> 
            <items> 
               <item item_no="654" quantity="1" />  
            </items> 
         </order> 
      </orders> 
      <addresses> 
         <address street="1099 18th St, Suite 2500" city="Denver" state="CO" zip="80202" />  
      </addresses> 
   </customer> 
</customers>
```

``` xml
<?xml version="1.0" ?> 
<xsl:stylesheet xmlns:xsl="http://www.w3.org/1999/XSL/Transform" version="1.0">
   <xsl:output method="xml" indent="yes" /> 
   <xsl:template match="/">
      <table>
         <xsl:apply-templates select="/customers/customer/orders/order" /> 
      </table>
   </xsl:template>
   <xsl:template match="order">
      <xsl:variable name="id" select="../../@id" /> 
      <xsl:apply-templates select="/customers/customer/addresses/address[../../@id =$id]">
         <xsl:with-param name="id" select="$id" /> 
         <xsl:with-param name="order_no" select="@order_no" /> 
      </xsl:apply-templates>
   </xsl:template>
   <xsl:template match="address">
      <xsl:param name="id" /> 
      <xsl:param name="order_no" /> 
      <row>
         <column name="CUSTOMER_ID">
            <xsl:value-of select="$id" /> 
         </column>
         <column name="ORDER_NO">
            <xsl:value-of select="$order_no" /> 
         </column>
         <column name="STREET">
            <xsl:value-of select="@street" /> 
         </column>
         <column name="CITY">
            <xsl:value-of select="@city" /> 
         </column>
         <column name="STATE">
            <xsl:value-of select="@state" /> 
         </column>
         <column name="ZIP">
            <xsl:value-of select="@zip" /> 
         </column>
      </row>
   </xsl:template>
</xsl:stylesheet>
```