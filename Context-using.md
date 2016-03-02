### 什么是context?
context通俗的讲就是上下文的意思，指的是应用中的一个基本环境，在Android中Context对象是经常用到的一个元素，用到context的情况也很多，例如：启动一个Activity,启动一个service,获取一个系统服务，创建一个View对象，获取资源文件，图片，theme/styles,外部存储目录，在解析layout布局，启动键盘，dialog,使用contentProvider时都需要用到context.
### context在Android中的分类
* Application 每一个应用都有且只有一个Application的实例，它是应用的一个单例，通过Activity或service的getApplication()方法获取，也可以通过context的getApplicationContext()方法获取，但无论怎么获取，最后得到的都是App的同一个单例。
* Activity/Service 他们都是继承与contextWrapper,ContextWrapper也是实现了context，当系统创建一个activity或是启动一个Service时，都需要传递一个context,Activity和service都是单独的一个context.(在activity或是service中可以用this关键字代表当前Activity或Service,具体可以去查看this关键字)
* BroadcastReceiver/ContentProvider 他们都不是一个context的实例，但当BroadcastReceiver接收广播时，创建ContentProvider时都会传递一个context的实例。
### 关于context的一个思考
当一个类中需要保存一个context的实例的引用，而该类的生命周期超过了你保存的Context的对象。这样可能就会出现问题，在你使用改context的时候，context已经被回收了，就会造成系统崩溃。。这时应该传入一个Application,Application的生命周期是最长的。

        private static RockManager rInstance;
        private Context context;

        public RockManager(Context context){
            this.context = context;
        }

        public static RockManager newInstance(Context context){
            if(rInstance!=null)
                return rInstance;
            rInstance = new RockManager(context);
            return rInstance;
        }


        //在传入context是最后传入Application的实例
        RockManager r1 = RockManager.newInstance(this);
        RockManager r2 = RockManager.newInstance(this.getApplicationContext());
### context的作用
在启动服务，绑定服务，发送广播，注册广播接收器，访问资源文件时，Application和Activity都可以使用，但当show a Dialog , start a Activity , inflation layout时application就不能使用了，只能使用activity了就。这些都是与用户界面有关系，而用户界面的处理只能交给Activity进行处理。

Infalting layouts是一个容易被忽略的问题，如果你读过这篇文章layout inflation，你就会明白这里面隐藏着一些坑…使用不同的Context就是会带你走向不同坑。当你使用LayoutInflator，并且使用Application Context后，它会返回一个View，但是这个View的主题和样式就会被忽略。这是因为，Activity 才是系统配置文件中的唯一持有主题和样式的Context。其他所有的Context都会使用系统默认的主题来渲染你的xml来生成View，最终就导致了界面并不是你想要的。


