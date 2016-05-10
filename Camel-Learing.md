### Meeting Camle

*At a high level, Camel is composed of processors, components, and routes. All of these are contained within the CamelContext.*

**CamelContext**, You can think of it as Camel’s runtime system, which keeps all the pieces together.

Table - **The services that the CamelContext provides**

| Service       | Description   |
| :------------ |:------------- |
| Components | Contains the components used. Camel is capable of loading components on the fly either by autodiscovery on the classpath or when a new bundle is activated in an OSGi container. |
| Endpoints | Contains the endpoints that have been created. |
| Routes | Contains the routes that have been added. |
| Type converters | Contains the loaded type converters. Camel has a mechanism that allows you to manually or automatically convert from one type to another. |
| Data formats | Contains the loaded data formats. |
| Registry | Contains a registry that allows you to look up beans. By default, this will be a JNDI registry. If you’re using Camel from Spring, this will be the Spring ApplicationContext. It can also be an OSGi registry if you use Camel in an OSGi container. |
| Languages | Contains the loaded languages. Camel allows you to use many different languages to create expressions. |

**DSL**, In Camel, DSL means a fluent Java API that contains methods named for EIP terms.

### Integration with camel
#### [Quartz Scheduler](https://quartz-scheduler.org/)

### The most commonly used components

| Component function | Component     | Camel documentation reference |
| :----------------- | :-----------: | :---------------------------- |
|File I/O| File/FTP  | http://camel.apache.org/file2.html & http://camel.apache.org/ftp2.html |
|Asynchronous messaging| JMS | http://camel.apache.org/jms.html |
|Using web services | CXF | http://camel.apache.org/cxf.html |
|Networking | MINA | http://camel.apache.org/mina.html |
|Working with databases | JDBC/JPA | http://camel.apache.org/jdbc.html & http://camel.apache.org/jpa.html |
|In-memory messaging | Direct/SEDA/VM | http://camel.apache.org/direct.html & http://camel.apache.org/seda.html & http://camel.apache.org/vm.html |
|Automating tasks | Timer/Quartz | http://camel.apache.org/timer.html & http://camel.apache.org/quartz.html |

### Reference

Book: Camle In Action