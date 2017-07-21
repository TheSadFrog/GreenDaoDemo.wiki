# 关于GreenDao

greenDao是一个将对象映射到SQLite数据库中的轻量且快速的ORM解决方案。关于greenDAO的概念可以看
官网：http://greenrobot.org/greendao/documentation
gitHub：https://github.com/greenrobot/greenDAO

# greenDAO 优势

1、高性能
2、容易使用
3、内存开销最小
4、精简的库（<100kb）
5、数据库加密
6、使用的人数多

# greenDao 3.0使用

GreenDao 3.0采用注解的方式来定义实体类，通过gradle插件生成相应的代码。


# 1、添加依赖

1、在根目录的
```
// In your root build.gradle file:
buildscript {
    repositories {
        jcenter()
        mavenCentral() // add repository
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:2.3.1'
        classpath 'org.greenrobot:greendao-gradle-plugin:3.2.2' // add plugin
    }
}
 
```
2、在要使用的module中添加

```
// In your app projects build.gradle file:
apply plugin: 'com.android.application'
apply plugin: 'org.greenrobot.greendao' // apply plugin
 
dependencies {
    compile 'org.greenrobot:greendao:3.2.2' // add library
}
```
# 2、自定义路径

在在要使用的module中添加

```
greendao {
    schemaVersion 1
    daoPackage 'org.greenrobot.greendao.db'
    targetGenDir 'src/main/java'
}
```

- schemaVersion ：指定数据库schema版本号，迁移等操作会用到。如果更改了实体类或者数据库模式，都必须增加数字。默认是从1开始的。

- daoPackage ：生成的DAO，DaoMaster和DaoSession，编译时会生成这三个东西。包名默认是entity所在的包。

- targetGenDir ：生成数据库文件的目录。默认为构建目录（ build / generated / source / greendao）中生成的源文件夹。

- generateTests：  设置为true以自动生成单元测试。

- targetGenDirTests：  应存储生成的单元测试的基本目录。默认为 src / androidTest / java。



# 3，创建一个User的实体类

```
@Entity
public class User {
    @Id 
    private Long id; 
    private String name; 
    @Transient 
    private int tempUsageCount; // not persisted  
}
```


# 5、MakeProject
编译项目，User实体类会自动编译，生成get、set方法并且会在com.anye.greendao.gen目录下生成三个文件；



# greendao中的注解

(一) @Entity 定义实体
       @nameInDb 在数据库中的名字，如不写则为实体中类名
      @indexes 索引
      @createInDb 是否创建表，默认为true,false时不创建
      @schema 指定架构名称为实体
      @active 无论是更新生成都刷新

(二) @Id
(三) @NotNull 不为null
(四) @Unique 唯一约束
(五) @ToMany 一对多
(六) @OrderBy 排序
(七) @ToOne 一对一
(八) @Transient 不存储在数据库中
(九) @generated 由greendao产生的构造函数或方法

# GreenDao使用

```
public class MyApplication extends Application {
 private DaoMaster.DevOpenHelper mHelper;
 private SQLiteDatabase db;
 private DaoMaster mDaoMaster;
 private DaoSession mDaoSession;
 public static MyApplication instances;
 @Override    public void onCreate() {
     super.onCreate();
     instances = this;
     setDatabase();
 }
 public static MyApplication getInstances(){
     return instances;
 }

/**
 * 设置greenDao
 */
private void setDatabase() {
    // 通过 DaoMaster 的内部类 DevOpenHelper，你可以得到一个便利的 SQLiteOpenHelper 对象。
    // 可能你已经注意到了，你并不需要去编写「CREATE TABLE」这样的 SQL 语句，因为 greenDAO 已经帮你做了。
    // 注意：默认的 DaoMaster.DevOpenHelper 会在数据库升级时，删除所有的表，意味着这将导致数据的丢失。
    // 所以，在正式的项目中，你还应该做一层封装，来实现数据库的安全升级。
    mHelper = new DaoMaster.DevOpenHelper(this, "notes-db", null);
    db = mHelper.getWritableDatabase();
    // 注意：该数据库连接属于 DaoMaster，所以多个 Session 指的是相同的数据库连接。 
    mDaoMaster = new DaoMaster(db); 
    mDaoSession = mDaoMaster.newSession();
}
public DaoSession getDaoSession() {
      return mDaoSession;
}
public SQLiteDatabase getDb() {
      return db;
  }
}
```
获取UserDao对象：

```
 mUserDao = MyApplication.getInstances().getDaoSession().getUserDao();

```
# 增删改查实现：

1、增

```
mUser = new User((long)2,"anye3");
mUserDao.insert(mUser);//添加一个
```

2、删

```
mUserDao.deleteByKey(id);
```

3、改

```
mUser = new User((long)2,"anye0803");
mUserDao.update(mUser);
```

4、查

```
List<User> users = mUserDao.loadAll();
String userName = "";
for (int i = 0; i < users.size(); i++) {
    userName += users.get(i).getName()+",";
}
mContext.setText("查询全部数据==>"+userName);
```


本文参考了：http://www.jianshu.com/p/4986100eff90

# 结束：

同步我的博客：http://zhouchatian.com
