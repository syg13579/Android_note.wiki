### SQLite 简介
Android数据持久化处理有几种方法，例如：文件存储，SharedPreferences,还有SQLite数据库，当数据量相对小的时候，可以用SharedPreferences进行存储，它是基于键值对的，SQLite是一种流行的关系型数据库管理系统，且还具有开源，符合标准，轻量级，单一层等特点，它已经被实现为一个简洁的C语言库，并且是Android软件栈的一部分。是Android自带的一种可靠的数据库。我们在 Android 中使用数据库所需的 API 在 android.database.sqlite 软件包中提供。

### 创建数据库
数据创建有两种方法，一种是自己通过SQLiteDatabase类自己创建方法，另外一种是通过辅助工具类SQLiteOpenHelper 进行数据库的创建，SQLiteOpenHelper 类中有一组有用的 API。当您使用此类获取对您数据库的引用时，系统将只在需要之时而不是 应用启动过程中执行可能长期运行的操作：创建和更新数据库。 您只需调用 getWritableDatabase() 或 getReadableDatabase()来进行对数据库的写和读的操作。。。
**注意：由于它们可能长期运行，因此请确保您在后台线程中调用 getWritableDatabase() 或 getReadableDatabase() ， 比如使用 AsyncTask 或 IntentService。**
由于SQLiteOpenHelper是抽象类，所以必须对SQLiteOpenHelper进行继承。
这有一个简单的实例

        public static class DataBaseHelper extends SQLiteOpenHelper {
            public DataBaseHelper(Context context) {
                //当前版本号为1 ,当版本号大于当前版本号的时候,就会执行onUpgrade方法,对数据库进行升级...
                super(context, "viewpager.db", null, 1);
            }

            @Override
            public void onCreate(SQLiteDatabase db) {
                db.execSQL("create table kv (k text primary key, v text)");
                //db.execSQL(createPeople);
            }

            @Override
            public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
                db.execSQL("DROP TABLE IF EXISTS kv");
                //db.execSQL("DROP TABLE IF EXISTS people");
                onCreate(db);
            }
        }

要访问您的数据库，请实例化 SQLiteOpenHelper 的子类：
DataBaseHelper db = new DataBaseHelper(context);

### 数据库的基本操作（增删改差）

        private final static String insert = "insert into kv values(?,?)";
        private final static String update = "update kv set v=? where k=?";
        private final static String delete = "delete from kv where k=?";
        private final static String query = "select v from kv where k=?";
        private final static String queryAll = "select * from kv";

        //根据主键查找是否存在该条数据
        public static boolean found(final String key) {
            Cursor cursor = getDb().getReadableDatabase().rawQuery(query, new String[]{key});
            boolean r = cursor.moveToFirst();
            cursor.close();
            return r;
        }

        //存储数据,如果数据存在则更新,如果不存在则保存
        public static boolean save(String key ,String value){
            if (key != null) {
                try {
                    if (found(key)) {
                        //更新数据的两种方式 1:系统提供的接口   2:执行SQL语句
                        //getDb().getWritableDatabase().update()
                        getDb().getWritableDatabase().execSQL(update, new String[]{value, key});
                    } else {
                        //保存数据的两种方式 1:系统提供的接口   2:执行SQL语句
                        //getDb().getWritableDatabase().insert()
                        getDb().getWritableDatabase().execSQL(insert, new String[]{key, value});
                    }
                    return true;
                } catch (Exception e) {
                }
            }
            return false;
        }

        //删除数据
        public static void delete(String key){
            if(key != null){
                //删除数据的两种方式 1:系统提供的接口   2:执行SQL语句
                //getDb().getWritableDatabase().delete()
                getDb().getWritableDatabase().execSQL(delete,new String[]{key});
            }
        }

        //根据条件读取数据
        public static String read(String key){
            String value = null;
            if (key != null) {
                //读取数据的两种方式 1:系统提供的接口   2:执行SQL语句
                //Cursor cursor2 = getDb().getReadableDatabase().query()
                Cursor cursor = getDb().getReadableDatabase().rawQuery(query, new String[]{key});
                if (cursor.moveToFirst()) {
                    value = cursor.getString(0);
                }
                cursor.close();
            }
            return value;
        }

        //读取所有数据
        public static void readAll(){
            Cursor cursor = getDb().getReadableDatabase().rawQuery(queryAll,null);
            if(cursor.moveToFirst()){
                Log.e("mainActivity"," total num : "+cursor.getCount());
                while (cursor.moveToNext()){
                    Log.e("mainActivity","key : "+cursor.getString(0)+"   value : "+cursor.getString(1));
                }
            }
        }


