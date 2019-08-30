# LDAP进阶

## 1. LDAP索引

### 1.1 索引匹配规则

索引是Directory Server使用的一种机制，可用于有效地查找与搜索条件匹配的条目。用于使用Filter进行搜索。
通常在LDAP中实现了三种基本索引匹配规则：

- `Equality Index`或`Value Index`用于标识包含与给定断言值完全匹配的属性值的条目。
- `Presence Index`用于标识包含给定属性的至少一个值的条目。
- `Substring Index`用于标识包含与给定子字符串断言匹配的属性值的条目。

各种LDAP服务器实现可能具有其他索引匹配规则。

### 1.2 索引使用成本

虽然适当的索引可以显着提高性能，但是添加到目录的每个索引也会产生相关的成本。每次添加，删除或修改目录中的条目都会导致更改受更改影响的所有索引。

子串索引是创建和更新成本最高的，并且存在索引的成本最低。显然，服务器上存在的索引越多，添加，删除或修改操作所需的时间就越长。

索引的次要副作用是每个索引显然需要一些存储来保存它。因此，每个索引都会增加数据存储的大小。

### 1.3 Apache DS中索引结构

Apache DS中索引存放在Server中的

`ou=indexes,ads-partitionId=分区名,ou=partitions,ads-directoryServiceId=default,ou=config`

目录中，每个分区都有独立的索引目录

![1550560684980](https://raw.githubusercontent.com/DaisikiJiao/ldap-notes/master/LDAP进阶.assets/1550560684980.png)

### 1.3 Apache DS中索引使用方式

要在Apache DS中使用索引，首先需要将需要设置为索引的属性添加至该分区的对应索引目录下

![1550560845120](https://raw.githubusercontent.com/DaisikiJiao/ldap-notes/master/LDAP进阶.assets/1550560845120.png)

需要添加的ObjectClass为ads-index类型，Apache DS定义了一些基于ads-index的子类，因为可能有不同类型的索引（JDBM、Orcale…）

​									基于ads-index的子类

| ObjectClass   | 类型       | 描述           |
| ------------- | ---------- | -------------- |
| ads-jdbmIndex | STRUCTURAL | JDBM类型的索引 |
| ……            | ……         | ……             |

​									ads-index类中包含的参数

| 参数                      | 默认值                   | 描述                                   |
| ------------------------- | ------------------------ | -------------------------------------- |
| ads-indexAttributeId      | N/A                      | attributeType名称或OID                 |
| ads-indexCacheSize        | 100                      | 缓存的key数量                          |
| ads-indexNumDupLimit      | 512                      | 在切换到辅助树之前允许的重复元素的数量 |
| ads-indexFilename         | 该参数名                 | 索引文件的名称                         |
| ads-indexWorkingDirectory | Directory Server工作目录 | 磁盘上存储索引的位置                   |

这里添加的ObjectClass是ads-jdbmIndex

同时需要在Schema Editor中定义Attribute时，根据需要选择索引的对应的Matching Rules。

![1550543149366](https://raw.githubusercontent.com/DaisikiJiao/ldap-notes/master/LDAP进阶.assets/1550543149366.png)

### 1.4 OpenLDAP中索引结构

OpenLDAP存放在Server中的`olcDatabase={1}db,cn=config`对象的olcDbIndex属性中

![1551172409914](https://raw.githubusercontent.com/DaisikiJiao/ldap-notes/master/LDAP进阶.assets/1551172409914.png)

### 1.5 OpenLDAP中索引使用方式

要在OpenLDAP中使用索引，下面通过为olcDatabase={1}bdb数据库文件创建一个"serviceId"属性（前提是serviceId这个属性已经定义）的索引为例

通过工具找到对应`olcDatabase={1}db,cn=config`对象，添加一个olcDbIndex属性

![1551235237484](https://raw.githubusercontent.com/DaisikiJiao/ldap-notes/master/LDAP进阶.assets/1551235237484.png)

并将属性设置值为`serviceId eq`，其中空格后的`eq`为索引所使用的匹配规则，若需要同时使用其他的匹配规则，则用逗号隔开

![1551235438281](https://raw.githubusercontent.com/DaisikiJiao/ldap-notes/master/LDAP进阶.assets/1551235438281.png)

### 1.6 常用的Attribute类型与Matching Rules

​										常用的Attribute类型

| 名称              | OID                           | 描述                   |
| ----------------- | ----------------------------- | ---------------------- |
| boolean           | 1.3.6.1.4.1.1466.115.121.1.7  | 布尔值                 |
| directoryString   | 1.3.6.1.4.1.1466.115.121.1.15 | Unicode（UTF-8）字符串 |
| distinguishedName | 1.3.6.1.4.1.1466.115.121.1.12 | LDAP DN                |
| integer           | 1.3.6.1.4.1.1466.115.121.1.27 | 整数                   |
| numericString     | 1.3.6.1.4.1.1466.115.121.1.36 | 数字字符串             |
| OID               | 1.3.6.1.4.1.1466.115.121.1.38 | 对象标识符             |
| octetString       | 1.3.6.1.4.1.1466.115.121.1.40 | 八位字节               |

​										常用的Matching Rules

| 名称                             | 类型       | 描述                       |
| -------------------------------- | ---------- | -------------------------- |
| booleanMatch                     | equality   | 布尔                       |
| caseIgnoreMatch                  | equality   | 不区分大小写，对空格不敏感 |
| caseIgnoreOrderingMatch          | ordering   | 不区分大小写，对空格不敏感 |
| caseIgnoreSubstringsMatch        | substrings | 不区分大小写，对空格不敏感 |
| caseExactMatch                   | equality   | 区分大小写，对空格不敏感   |
| caseExactOrderingMatch           | ordering   | 区分大小写，对空格不敏感   |
| caseExactSubstringsMatch         | substrings | 区分大小写，对空格不敏感   |
| distinguishedNameMatch           | equality   | 专有名称                   |
| integerMatch                     | equality   | 整数                       |
| integerOrderingMatch             | ordering   | 整数                       |
| numericStringMatch               | equality   | 数字的                     |
| numericStringOrderingMatch       | ordering   | 数字的                     |
| numericStringSubstringsMatch     | substrings | 数字的                     |
| octetStringMatch                 | equality   | 八位字符串                 |
| octetStringOrderingStringMatch   | ordering   | 八位字符串                 |
| octetStringSubstringsStringMatch | ordering   | 八位字符串                 |
| objectIdentiferMatch             | equality   | 对象标识符                 |

## 2. LDAP同步复制

同步复制机制（简称syncrepl）是消费方的一个复制引擎，能让消费者服务器维护一个抽取片段的影子副本。

syncrepl使用LDAP内容同步协议作为服务器之间同步数据所使用的协议。LDAPSync(replication)提供-一个有状态的复制，它同时支持拉模式(pull-mode) 和推( push-mode)模式同步，并且不要求使用历史存储。在拉模式同步下，消费者定期拉取提供者(master) 服务器的内容来更新本地目录树并应用。在推模式同步下，消费者监听提供者实时发送的更新信息。因为协议不要求历史存储，所以提供者不需要维护任何接收到的更新日志。(注意，syncrepl 引擎是可扩展的，并支持未来新增的复制协议。)

syncrepl通过维护和交换同步cookie来保持对复制内容的状态跟踪。因为syncrepl消费者和提供者维护它们的内容状态，所以消费者可以拉取提供者的内容来执行增量同步，只需要请求那些最新的提供者内容条目。syncrepl也通过维护复制状态方便了复制的管理。消费者副本可以在任何同步状态下从一个消费方或一个提供方的备份来构建。syncrepl能自动重新同步消费者副本到和当前的提供者内容一致的最新状态。

syncrepl同时支持拉模式(pull-mode) 和推模式( push-mode)两种。在它基本的refreshOnly同步模式下，提供者使用基于拉模式的同步，这里消费者服务器不需要被跟踪并且不维护历史信息。需要提供者处理的定期的拉请求信息，包含在请求本身的同步cookie里面。为了优化基于拉模式的同步，syncrepl把LDAP同步协议的当前阶段当成它的删除阶段一样，而不是频繁地回滚完全重载。为了更好地优化基于拉模式的同步，提供者可以维护一个按范围划分的会话日志作为历史存储。在它的refreshAndPersist同步模式下，提供者使用基于推模式的同步。提供者维护对请求了一个持久性搜索的消费者服务器的跟踪,并且当提供者复制内容修改的时候向它们发送必要的更新。

## 3. LDAP Schema 动态扩展(Apache DS)

### 3.1 Apache DS中的Schema结构

Apache DS中定义的Schema存放在Server中的

`cn=Schema名称,ou=schema`目录中，目录存放了Apache DS中所有定义的Schema，每个Schema目录中包含以下ou。

![1550648539520](https://raw.githubusercontent.com/DaisikiJiao/ldap-notes/master/LDAP进阶.assets/1550648539520.png)

​										各个ou目录描述如下表

| ou                   | 描述                         |
| -------------------- | ---------------------------- |
| ou=attributeTypes    | 存放的Schema中定义的属性类型 |
| ou=comparators       | 比较                         |
| ou=ditContentRules   | dit内容规则                  |
| ou=ditStructureRules | dit结构规则                  |
| ou=matchingRules     | 匹配规则                     |
| ou=matchingRuleUse   | 匹配规则使用                 |
| ou=nameForms         | 名称形式                     |
| ou=normalizers       | 标准化方式                   |
| ou=objectClasses     | 对象                         |
| ou=syntaxCheckers    | 形式检查器                   |
| ou=syntax            | 形式                         |

其中常用的有attributeTypes，objectClass，分别对应该Schema中定义的属性，类。

![1550649145941](https://raw.githubusercontent.com/DaisikiJiao/ldap-notes/master/LDAP进阶.assets/1550649145941.png)

attributeType和objectClasses目录中，目录对象结构分别为metaAttributeType，metaObjectClass，分别描述的是属性信息以及对象信息。

### 3.2  动态扩展Schema的方案

目前在Apache DS中更新Schema的思路：

1. 添加 / 修改 该Schema中attributeType目录中的metaAttributeType对象
2. 添加 / 修改 该Schema中objectClasses目录中的metaObjectClass对象
3. 重新加载Server中的Schema，随后可修改存放在分区中的自定义objectClass对象，扩展该objectClass的属性

存在的问题：

- 尝试将自定义attribute添加到metaObjectClass中发生其他异常，无法编辑metaObjectClass中的数据
- 官方未提供reload Schema接口，目前尚不清楚ldapConnection类中的loadSchema是否为重新加载Schema方法

进展：

查看官方JavaDoc，寻找到一些能够操作Schema的对象类型，包括Schema对象、Attribute对象和ObjectClass等对象，以及对应的registries

![1550731616001](https://raw.githubusercontent.com/DaisikiJiao/ldap-notes/master/LDAP进阶.assets/1550731616001.png)

其中`org.apache.directory.api.ldap.schema.manager.impl`包含了一个`DefaultSchemaManager`类，通过该类可以处理所有Schema操作（添加，删除，修改）。

通过`org.apache.directory.ldap.client.api`包中的`DefaultSchemaLoader`类，在创建时传入`LdapConnection`对象，可加载当前连接Apache DS中的Schema到内存，再通过`DefaultSchemaManager`类来对加载的Schema进行操作。

**经测试，在Apache Directory的Server端中，这些Schema的操作仅限于Client本地。**

### 3.3 结论

Apache DS不支持动态扩展Schema，要实现对Schema的扩展必须定义好Attribute后，重新启动Apache DS，才能在metaObjectClass中 添加 / 修改 对应的Attribute。

## 4. LDAP Schema动态扩展(OpenLDAP)

### 4.1 OpenLDAP中的特性

- 在2.4版本后支持修改Schema，但是并不能通过命令直接删除Schema

![1550800196209](https://raw.githubusercontent.com/DaisikiJiao/ldap-notes/master/LDAP进阶.assets/1550800196209.png)

- OpenLDAP支持动态目录服务

![1550800613563](https://raw.githubusercontent.com/DaisikiJiao/ldap-notes/master/LDAP进阶.assets/1550800613563.png)

- 在2.4以前的版本中，OpenLDAP 使用 slapd.conf 配置文件来进行服务器的配置，而2.4开始则使用 slapd.d 目录保存细分后的各种配置，这一点需要注意，其数据存储位置即目录 /etc/openldap/slapd.d 。尽管该系统的数据文件是透明格式的，还是建议使用 ldapadd, ldapdelete, ldapmodify 等命令来修改而不是直接编辑。

![1550822348671](https://raw.githubusercontent.com/DaisikiJiao/ldap-notes/master/LDAP进阶.assets/1550822348671.png)

### 4.2 OpenLDAP的目录结构

OpenLDAP包含两个database，一个是用户存放数据的database，默认名为bdb（以Berkeley DBBDB作为后端数据库时），另一个是存放OpenLDAP配置的database，名为config，每个database都有各自的目录

![1551237114332](https://raw.githubusercontent.com/DaisikiJiao/ldap-notes/master/LDAP进阶.assets/1551237114332.png)

首先需要讲一下OpenLDAP的配置，因为OpenLDAP在启动时是根据配置来建立目录结构的。

以2.4版本为准，2.4之后的文件配置方式有所区别：

2.3版本中Directory服务器配置文件在安装目录下的slapd.conf文件，决定了启动时加载哪些Schema，定义登录的用户名密码，或用户登录后所能看到的database根目录等等选项

![1550826631736](https://raw.githubusercontent.com/DaisikiJiao/ldap-notes/master/LDAP进阶.assets/1550826631736.png)

2.4版本之后，在`./slapd.d`目录中以目录形式存放配置，并且**支持动态修改配置**，但保留了之前版本中的slapd.conf文件，2.4中可在服务端安装目录中通过命令

```sh
slaptest -f slapd.conf -F slapd.d
```

将slapd.conf转换2.4对应的`./slapd.d`目录，目录结构如下所示：

![1551064140106](https://raw.githubusercontent.com/DaisikiJiao/ldap-notes/master/LDAP进阶.assets/1551064140106.png)

------

使用Apache DS Studio连接OpenLDAP服务成功，使用Apache Directory API创建目录成功，并且创建速度比Apache DS服务快了至少50%，但是并未直接从Apache DS Studio中看到OpenLDAP的配置目录和Schema目录。

![1550827701955](https://raw.githubusercontent.com/DaisikiJiao/ldap-notes/master/LDAP进阶.assets/1550827701955.png)

需要访问config database下的`cn=config`目录，要先停止服务，并且编辑slapd.conf文件，添加以下内容：

```
# before the first database definition
database config
# NOTE: the suffix is hardcoded as cn=config and 
# MUST not have a suffix directive
# normal rules apply - rootdn can be anything you want
# but MUST be under cn=config
rootdn "cn=admin,cn=config"
# use any of the supported password formats e.g. {SSHA} etc
# or plaintext as shown
rootpw config
```

目的是以用户名`cn=admin,cn=config`，密码为config的身份登录时，显示config目录

但是在Apache Directory Studio连接OpenLDAP时无法同时显示多个根目录，所以只能在配置连接时，选择BaseDN为`cn=config`

![1551248731141](https://raw.githubusercontent.com/DaisikiJiao/ldap-notes/master/LDAP进阶.assets/1551248731141.png)

重新连接后正常显示`cn=config`目录

![1551247115572](https://raw.githubusercontent.com/DaisikiJiao/ldap-notes/master/LDAP进阶.assets/1551247115572.png)

### 4.3 OpenLDAP动态扩展Schema的方式

首先需要添加自定义的Schema，可以使用Apache Directory Studio的Schema Editor编辑好自定义的Attribute和ObjectClass，并导出为OpenLDAP格式的.schema文件。

![1551255189438](https://raw.githubusercontent.com/DaisikiJiao/ldap-notes/master/LDAP进阶.assets/1551255189438.png)

将导出后的.schema文件放入到OpenLDAP安装目录的`./schema`文件夹中，并在安装目录下的slapd.conf文件中添加

```
include		./schema/文件名.schema
```

然后再执行命令，将配置好的slapd.conf文件重新转换成目录形式的配置，此时.schema文件将被转化为ldif文件，在./slapd.d/cn=config/cn=schema目录中被添加（cn={index}文件名.ldif，其中index为序号）。

```sh
slaptest -f slapd.conf -F slapd.d
```

![1551255938865](https://raw.githubusercontent.com/DaisikiJiao/ldap-notes/master/LDAP进阶.assets/1551255938865.png)

自定义Schema添加后，重新启动OpenLDAP服务，将会在cn=schema,cn=config中看到添加后的Schema，对象类型为olcSchemaConfig。

![1551256310003](https://raw.githubusercontent.com/DaisikiJiao/ldap-notes/master/LDAP进阶.assets/1551256310003.png)

新增或修改一条olcAttributeTypes属性，即可完成对属性的扩展或修改，其中olcAttributeTypes属性值按照如下格式填写

```
描述：
{序号}( 属性oid NAME '参数名' DESC '描述' EQUALITY （匹配规则） SUBSTR （子串匹配规则） SYNTAX 属性类型{长度} SINGLE-VALUE（是否单值，否则不填） )
例子：
{17}( 1.1.2.1.3 NAME 'serviceName' DESC '服务资源名称' EQUALITY caseIgnoreMatch SUBSTR caseIgnoreSubstringsMatch SYNTAX 1.3.6.1.4.1.1466.115.121.1.15{200} SINGLE-VALUE )
```

新增或修改一条olcObjectClasses属性，即可完成对类的扩展或修改，其中olcObjectClasses属性值按照如下格式填写

```
描述：
{序号}( 类oid NAME '类名' DESC '描述' 类的定义 MUST ( 类中的必填参数，以$隔开 ) MAY ( 类中的非必填参数，以$隔开 ) )
例子：
{0}( 1.1.2.2.1 NAME 'serviceResource' DESC '服务资源对象' STRUCTURAL MUST ( isAdminStop $ isDel $ serviceCode $ serviceId $ serviceName $ serviceNature $ serviceNumber $ serviceShortName $ serviceUrl $ workStatus $ standardVersion $ busCode $ protocolType $ resourceType $ resourceDetailType $ serviceType ) MAY ( routerWay $ techFrame $ proxyServiceUrl $ httpMethod $ nodeId $ nodeCode $ entranceNode $ test ) )
```

修改完成后立即生效。