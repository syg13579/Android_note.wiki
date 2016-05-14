### Android 异步消息处理
消息处理首先得具备几个条件
* 接收并存放消息的队列
* 循环处理消息队列的线程
* 消息的实体
* 发送和处理消息的方法
异步消息处理就是指：异步消息处理线程启动后进入一个无限的循环体之中，每循环一次，取出一条消息体，通过回调传给处理消息的方法，当消息队列没有消息时，异步消息处理线程堵塞等待，直到有新的消息体进入消息队列。

在Android系统中，消息处理又是怎么实现的呢，是通过Handler Looper ,MessageQueue ,Message 这几个类来完成的
Handler:是用来发送和处理消息的，一个Handler只能绑定一个线程和一个MessageQueue
Looper:用来创建并维护MessageQueue(消息队列)的，一个线程只能有一个Looper.Looper是通过Looper.prepare()进行创建的，UI线程在启动时就启动的一个Looper,所以在主线程不需要我们去手动创建一个Looper,可以直接拿来用
MessageQueue 和Message就比较好理解了，一个是消息队列，一个是消息
### 工作原理

        private static void prepare(boolean quitAllowed) {
            if (sThreadLocal.get() != null) {
                throw new RuntimeException("Only one Looper may be created per thread");
            }
            sThreadLocal.set(new Looper(quitAllowed));
        }

        /**
         * Initialize the current thread as a looper, marking it as an
         * application's main looper. The main looper for your application
         * is created by the Android environment, so you should never need
         * to call this function yourself.  See also: {@link #prepare()}
         */
    public static void prepareMainLooper() {
        prepare(false);
        synchronized (Looper.class) {
            if (sMainLooper != null) {
                throw new IllegalStateException("The main Looper has already been prepared.");
            }
            sMainLooper = myLooper();
        }
    }

    /**
     * Returns the application's main looper, which lives in the main thread of the application.
     */
    public static Looper getMainLooper() {
        synchronized (Looper.class) {
            return sMainLooper;
        }
    }

    /**
     * Run the message queue in this thread. Be sure to call
     * {@link #quit()} to end the loop.
     */
    public static void loop() {
        final Looper me = myLooper();
        if (me == null) {
            throw new RuntimeException("No Looper; Looper.prepare() wasn't called on this thread.");
        }
        final MessageQueue queue = me.mQueue;

        // Make sure the identity of this thread is that of the local process,
        // and keep track of what that identity token actually is.
        Binder.clearCallingIdentity();
        final long ident = Binder.clearCallingIdentity();

        for (;;) {
            Message msg = queue.next(); // might block
            if (msg == null) {
                // No message indicates that the message queue is quitting.
                return;
            }

            // This must be in a local variable, in case a UI event sets the logger
            Printer logging = me.mLogging;
            if (logging != null) {
                logging.println(">>>>> Dispatching to " + msg.target + " " +
                        msg.callback + ": " + msg.what);
            }

            msg.target.dispatchMessage(msg);

            if (logging != null) {
                logging.println("<<<<< Finished to " + msg.target + " " + msg.callback);
            }

            // Make sure that during the course of dispatching the
            // identity of the thread wasn't corrupted.
            final long newIdent = Binder.clearCallingIdentity();
            if (ident != newIdent) {
                Log.wtf(TAG, "Thread identity changed from 0x"
                        + Long.toHexString(ident) + " to 0x"
                        + Long.toHexString(newIdent) + " while dispatching to "
                        + msg.target.getClass().getName() + " "
                        + msg.callback + " what=" + msg.what);
            }

            msg.recycleUnchecked();
        }
    }

再使用Looper之前必须先调用prepare() 和loop()方法，可以看到prepare()是创建了一个Looper对象

        private Looper(boolean quitAllowed) {
            mQueue = new MessageQueue(quitAllowed);
            mThread = Thread.currentThread();
        }

而Looper的构造方法中创建了一个队列
我们再看Looper中的loop()方法，它是写了一个死循环来遍历messageQueue，取消消息并通过msg.target.dispatchMessage(msg);来处理消息，而msg.target就是handler对象。

下面再看看Hanler的发送和处理消息的方法
最常用的发送消息的方法有两类 Handler.sendMessage() 和 Handler.post(),下面具体来看

        public final boolean sendMessage(Message msg)
        {
            return sendMessageDelayed(msg, 0);
        }

        public final boolean sendEmptyMessage(int what)
        {
            return sendEmptyMessageDelayed(what, 0);
        }

        public final boolean sendEmptyMessageDelayed(int what, long delayMillis) {
            Message msg = Message.obtain();
            msg.what = what;
            return sendMessageDelayed(msg, delayMillis);
        }

        public final boolean sendMessageDelayed(Message msg, long delayMillis)
        {
            if (delayMillis < 0) {
                delayMillis = 0;
            }
            return sendMessageAtTime(msg, SystemClock.uptimeMillis() + delayMillis);
        }

        public boolean sendMessageAtTime(Message msg, long uptimeMillis) {
            MessageQueue queue = mQueue;
            if (queue == null) {
                RuntimeException e = new RuntimeException(
                        this + " sendMessageAtTime() called with no mQueue");
                Log.w("Looper", e.getMessage(), e);
                return false;
            }
            return enqueueMessage(queue, msg, uptimeMillis);
        }

        private boolean enqueueMessage(MessageQueue queue, Message msg, long uptimeMillis) {
            msg.target = this;
            if (mAsynchronous) {
                msg.setAsynchronous(true);
            }
            return queue.enqueueMessage(msg, uptimeMillis);
        }


    }

通过上面可以看到，我们既可以发送消息，也可以发送空的消息（空消息只是包含what）,**Message的创建是通过Message.obtain();来创建的**，所以我们以后用的时候也尽量用这个方法，最后调用了enqueueMessage方法，msg.target = this；这个可以看到Handler把自己付给了Message.target,**[前面已经讲了，处理消息的时候调用了msg.target.dispatchMessage(msg);这个target就在这里赋值的]**。
看另外一种发送消息的方法

        public final boolean post(Runnable r)
        {
            return  sendMessageDelayed(getPostMessage(r), 0);
        }

        private static Message getPostMessage(Runnable r) {
            Message m = Message.obtain();
            m.callback = r;
            return m;
        }
通过上面的代码可以清楚的看到，当执行一个任务（Runnable）的时候,调用了post,把Runnable赋给了Message的callback，然后发送到了消息队列。

下面再看看Handler处理消息的方法


        /**
         * Subclasses must implement this to receive messages.
         */
        public void handleMessage(Message msg) {
        }

        /**
         * Handle system messages here.
         */
        public void dispatchMessage(Message msg) {
            if (msg.callback != null) {
                handleCallback(msg);
            } else {
                if (mCallback != null) {
                    if (mCallback.handleMessage(msg)) {
                        return;
                    }
                }
                handleMessage(msg);
            }
        }
        private static void handleCallback(Message message) {
            message.callback.run();
        }

我们知道Looper在循环消息队列的时候，取出消息时调用了Message.target.dispatchMessage()方法。从上面可以看到当消息体中有Runnable的时候，直接调用了Runnable的run方法。执行了此任务（Runnable）,当发送的是普通消息时就调用了handleMessage(msg)方法，而handleMessage(msg)是个空方法，所以当我们新建一个Handler的时候需要重写handleMessage方法。

### 实例Demo
下面我们来看一个Demo,来具体感受一下消息处理机制，我写的是个倒计时计时器的例子，我们发送短信验证码的时候一般都会用到，我们设置的时长是60s,具体看下面代码。

        private TextView b1;
        private Handler handler;
        
        
        handler = new Handler(){
            @Override
            public void handleMessage(Message msg) {
                super.handleMessage(msg);
                switch (msg.what){
                    case 1:
                        if(msg.getData().getInt("s_num",0)==0){
                            b1.setText("显示");
                            b1.setEnabled(true);
                        }else {
                            b1.setText(msg.getData().getInt("s_num",0)+"s");
                        }
                        break;
                    default:
                        break;
                }
            }
        };
        Executors.newSingleThreadExecutor().submit(new TimeTask(10,handler));


        public class TimeTask implements Runnable{
            private int s;
            private Handler handler;
            public TimeTask(int s,Handler handler){
                this.s = s;
                this.handler = handler;
            }
            @Override
            public void run() {
                Log.e("time:" ,"time:"+Thread.currentThread().getName());
                Thread.currentThread().getName();
                for(int i=s-1;i>=0;i--){
                    try {
                        Thread.sleep(1000);
                        Message message = Message.obtain();
                        Bundle bundle = new Bundle();
                        bundle.putInt("s_num",i);
                        message.setData(bundle);
                        message.what = 1;
                        handler.sendMessage(message);
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                    }
                }
            }
        }
通过上面的代码就已经能看的很清楚了。。。。。。。。