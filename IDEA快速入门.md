# IDEA简介
  IDEA全称IntelliJ IDEA, 官方给出的评价：The Most Intelligent JAVA IDE, 这么霸气的宣传语会不会招来其它同学的吐嘈？秉承腾讯正直的价值观，我们把它改写：One of the most intelligent development tools.  自从用上这款高逼格IDE, 再也回不到eclipse的年代了，官方给出了25个特色功能，参考百度百科介绍http://dwz.cn/24RFHJ , 结合自已的使用经验，在以下几方面感受到它的便利：
  1.智能提示
   创建或引入项目的时候，会自动引入缺少的包，特别是使用maven构建尤其方便，真找不着的还可以search in the net，键入代码的时候，区分大小写的智能提示，自动引入包，如果有重名的会列出所有选择，比myeclipse 的更聪明，至于聪明到什么程度，建议你真实体验一把
  2.工具集成
   IDEA官方plugin repostiory库没有eclipse plugins丰富，但自身集成好了很多常用工具，例如：ant, maven, svn, git, console terminate（打开方式：Tools--Open Terminal）， ssh工具（打开方式：Tools--Start SSH session），DB连接工具（打开方式：View--Tool Windows--Database）等
  3. 无缝接入eclipse, myeclipse
   很多刚上手IDEA的同学苦恼之前在eclipse上的快捷键在IDEA上不好使，其实可以将IDEA的快捷键模式调整成eclipse模式，这样依旧使用eclipse键模式能快速提升开发效率，其次IDEA也能直接打开.project的文件的项目，也能导出eclipse的项目。
  4. 更小体积，更快速度
   单个IDEA window虽支持打开多个项目，但一般建议打开一个项目，IDEA能快速打开包含很多module的大项目，事实证明比myeclipse快很多，另外查找文件、代码速度也很酸爽。
# IDEA环境搭建
  官方提供Ultimate Edition(旗舰版)和Community Edition(社区版)， 两者区别，社区版功能有限，不支持J2EE/Spring等, 旗舰版功能全面，但属于收费版本（30天试用期），我们下载旗舰版，并在网上寻找破解，下载地址：http://dwz.cn/24SNV1
  因为理财通后台管理系统基于SVN + JDK1.6 + Maven 3.2.5开发管理工具来构建，所以接下来以这三个工具结合示范
##  安装成功后，打开界面如下：
![p1]()
1. 创建新项目，支持创建普通JAVA、J2EE、Scala、Spring等项目，也支持通过Maven、Gradle等构建工具来创建新项目
2. 导入项目，支持导入eclipse project / maven project / gradle build
3. 打开文件夹或文件
4. 从版本库中checkout code, 支持github / git / SVN / CVS等。
 
## 我们选择check out from version control中Subversion从SVN服务器上下载理财通后台管理系统代码。（注意：IDEA 14版本以上是通过SVN命令行工具来操作，所以需提前安装TortoiseSVN，并选中命令行模式）

## 下载到磁盘指定目录下，然后选择import project导入，选中mch_app-finance下的POM文件即可导入开发环境， 工具会根据POM中dependency关联出所有依赖，放置在Externel Libraries(下图红色标识处），显示结构如下

PS:只要项目及子模块下POM文件间关系及相关依赖没问题，都能正常到达这一步，有问题的POM就另当别论，先解决POM问题，例如：执行mvn dependency:tree查看POM树形结构是否正确等等。
##  接下来对项目进行相关配置

1. File Encoding (File -> Settings)
PS: 相关功能看标识符大家也都能理解，不做详细解释，重点关注下底部Properties Files的checkbox框，选中后会将项目下的properties文件转成ascii格式，和执行如下命令效果是一致的：native2ascii -encoding utf-8 <源文件> <目的文件>
2. 调整成Eclipse快捷键（File -> Setting, 搜索keymap)

 
3. 集成本地maven工具
PS：IDEA既支持自带Maven， 也允许集成本地maven, 建议都集成自已本地安装的maven, 毕竟使用命令行比使用工具还是好使很多。
4. Java compile level (File -> setting 搜索：java compile)
 


Ps: 设置项目的编译级别，后台管理系统目前用的都是java 1.6
5. 查看项目structure(重点关注）
Ps: 这块展示当前项目使用JDK版本，项目包含的所有子模块，项目关联的libraries, 项目下包含的War等，IDEA会将项目中存在的问题以红色字体突显出来

6. 如何运行Web项目（Edit Configuration -> Local Tomcat)
 

PS: 第一幅图指定本地的Tomcat路径、JDK路径、Http端口、JMX端口
    第二幅图指定运行的War包，IDEA会列出项目下所有War供大家选择
以上列出的是IDEA下的一些常用操作，更多的操作请大家自己摸索或参考网络资料。