## LDAP服务概念介绍

### 1. 目录服务

目录是一个为查询、浏览和搜索而优化的专业分布式数据库，它呈树状结构组织数据，就好象Linux/Unix系统中的文件目录一样。目录数据库和关系数据库不同，它有优异的读性能，但写性能差，并且没有事务处理、回滚等复杂功能，不适于存储修改频繁的数据。所以目录天生是用来查询的，就好象它的名字一样。

目录服务是由目录数据库和一套访问协议组成的系统。类似以下的信息适合储存在目录中：

- 企业员工信息，如姓名、电话、邮箱等；
- 公用证书和安全密钥；
- 公司的物理设备信息，如服务器，它的IP地址、存放位置、厂商、购买时间等；

LDAP是轻量目录访问协议(Lightweight Directory Access Protocol)的缩写，LDAP是从X.500目录访问协议的基础上发展过来的，目前的版本是v3.0。实现LDAP目录服务软件有ApacheDS、Active Directory、OpenLDAP等等。

### 2.  LDAP特点

- LDAP的结构用树来表示，而不是用表格。正因为这样，就不能用SQL语句了
- LDAP可以很快地得到查询结果，不过在写方面，就慢得多
- LDAP提供了静态数据的快速查询方式
- Client/server模型，Server 用于存储数据，Client提供操作目录信息树的工具
- 这些工具可以将数据库的内容以文本格式（LDAP 数据交换格式，LDIF）呈现
- LDAP是一种开放Internet标准，LDAP协议是跨平台的Interent协议

### 3. LDAP组织数据的方式

![1551668767675](https://raw.githubusercontent.com/DaisikiJiao/ldap-notes/master/LDAP服务概念介绍.assets/1551668767675.png)

我们知道，像MySQL数据库，数据都是按记录一条条记录存在表中。而LDAP数据库，是树结构的，数据存储在叶子节点上的，这点就类似于操作系统中的文件夹概念，所以数据存储方式如上图所示。

为什么要用LDAP目录树来存储数据，用MySQL等其他数据库不行吗，为什么非要搞出一个树形的数据库呢？这是因为用树形结构存储数据，查询效率更高（具体为什么，可以看一下关系型数据库索引的实现原理——B树/B+树）。在某些特定的场景下，使用树形数据库更理想。比如：需要储存大量的数据，而且数据不是经常更改，需要很快速的查找。

下面会结合上图继续介绍相关概念

### 4. 基本概念

#### 4.1 Entry

在上图中，整个目录信息集可以表示为一个目录信息树，树中的每一个节点都是一个条目，条目也叫记录项，是LDAP中最基本的颗粒，就像是数据库中的记录。

那该怎么表示条目的位置呢？这里需要引入三个概念`DN`、`RDN`和`Base DN`

- `DN`：每一个条目都有唯一的标识名DN(Distinguished Name)，如上图中`cn=baby`这个条目的DN为`"cn=baby,ou=marketing,ou=people,dc=mydomain,dc=org"`。通过DN的层次型语法结构，可以方便地表示出条目在LDAP树中的位置，通常用于检索。（类似于文件系统中的文件路径）
- `RDN`：相对辨别名`RDN`(Relative DN)，如`cn=baby`这个条目的RDN就为`cn=baby`，类似于文件系统中的文件名
- `Base DN`：LDAP目录树的最顶部就是根，也就是Base DN，如上图中目录信息树的Base DN为`"dc=mydomain,dc=org"`

#### 4.2 Attribute

每个条目都可以有很多属性（Attribute），比如常见的人都有姓名、地址、电话等属性。每个属性都有名称及对应的值，属性值可以有单个、多个，比如你有多个邮箱。

那么就可以解释一下上图中出现的`ou=people`、`cn=admin`、`cn=baby`……等等的含义了，其实就是该条目中的**其中一个**属性和其对应的值，并且把这个属性作为该条目的RDN（为什么说是其中一个属性，打个比方，在文件夹里边有一张照片和一份音频文件，这张照片和音频文件都有自己的文件格式属性，文件名则是文件格式属性的值…同时这些文件又有他们各自的属性，如照片大小，音频长度等）

在LDAP中已经设计了一些常见的属性，如人员组织机构中的属性：

| 属性                   | 别名 | 语法             | 描述             | 值（举例）           |
| ---------------------- | ---- | ---------------- | ---------------- | -------------------- |
| commonName             | cn   | Directory String | 姓名             | sean                 |
| surname                | sn   | Directory String | 姓               | Chow                 |
| organizationalUnitName | ou   | Directory String | 单位（部门）名称 | IT_SECTION           |
| organization           | o    | Directory String | 组织（公司）名称 | example              |
| telephoneNumber        |      | Telephone Number | 电话号码         | 110                  |
| objectClass            |      |                  | 内置属性         | organizationalPerson |

#### 4.3 ObjectClass

在这里对象的作用是当做属性的集合，并且定义这些属性的组合规则。

![1551690052569](https://raw.githubusercontent.com/DaisikiJiao/ldap-notes/master/LDAP服务概念介绍.assets/1551690052569.png)

LDAP预想了很多人员组织机构中常见的对象，并将其封装成对象类。比如人员（person）含有姓（sn）、名（cn）、电话(telephoneNumber)、密码(userPassword)等属性，单位职工(organizationalPerson)是人员(person)的继承类，除了上述属性之外还含有职务（title）、邮政编码（postalCode）、通信地址(postalAddress)等属性。

通过对象类可以方便的定义条目类型。每个条目可以直接继承多个对象类，这样就继承了各种属性。如果2个对象类中有相同的属性，则条目继承后只会保留1个属性。对象类同时也规定了哪些属性是基本信息，必须含有(Must 活Required，必要属性)：哪些属性是扩展信息，可以含有（May或Optional，可选属性）。

对象类有三种类型：结构类型（Structural）、抽象类型(Abstract)和辅助类型（Auxiliary）。结构类型是最基本的类型，它规定了对象实体的基本属性，每个条目属于且仅属于一个结构型对象类。抽象类型可以是结构类型或其他抽象类型父类，它将对象属性中共性的部分组织在一起，称为其他类的模板，条目不能直接集成抽象型对象类。辅助类型规定了对象实体的扩展属性。每个条目至少有一个结构性对象类。

#### 4.4 Schema

对象和属性不是随便定义的，需要符合一定的规则，而这个规则可以通过Schema制定出自己所需要的对象和属性。

对象类（ObjectClass）、属性类型（AttributeType）、语法（Syntax）分别约定了条目、属性、值，他们之间的关系如下图所示。所以这些构成了模式(Schema)——对象类的集合。条目数据在写入时通常需要接受模式检查，它确保了目录中所有的条目数据结构都是一致的。

![1551690657449](https://raw.githubusercontent.com/DaisikiJiao/ldap-notes/master/LDAP服务概念介绍.assets/1551690657449.png)

#### 4.5 LDIF 

LDIF（LDAP Data Interchange Format，数据交换格式）是LDAP数据库信息的一种文本格式，用于数据的导入导出，每行都是“属性: 值”对，不同的LDAP服务由于对对象的定义有所差别，因此在使用自定义Schema产生的对象时，导入会出错。