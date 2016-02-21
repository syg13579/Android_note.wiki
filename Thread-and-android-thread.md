今天主要讲讲线程（Thread）,和线程在android中的使用
### 什么是进程和线程？
进程一般我们可以看作为一个运行程序，独立的拥有资源和内存空间和cpu资源，进程独立存在于系统之中，进程让系统中的程序并发执行称为现实，但如果需要在一个程序中也需要并发执行的？？线程就出现了，，线程存在于进程之中，进程中的所有线程共同拥有进程中的所有资源，，每个线程独立执行，实现让一个程序并发执行。
### java中的线程的实在
在java中实现线程有两种方法，一个是继承Thread类，一个是实现Runnable接口，如果你看了java源码的话就会发现，Thread类其实也是Runnable接口，两种方式都要重写run方法


    Thread thread = new Thread(){
        @Override
        public void run() {
            //业务代码
        }
    };

    Runnable runnable = new Runnable() {
        @Override
        public void run() {
            //业务代码
        }
    };
    public void threadRun(){
        thread.start();
        new Thread(runnable).start();

    }

**但是在代码中尽量不要用new Thread().start().这种方法进行，**
要做到“代码提交”和任务执行两个步骤解耦
用java.util.concurrent 保重的Executor去新建线程去执行任务操作，但Executor接口需要实现，，但这点完全不用我们操心，，在这个包中有个工厂类Executors给我提供了一些实现Executor的方法，我们可以直接拿来用，不用自己再写了，，具体可以参考文档，，
### Android中线程的实在
在java中的线程实现在android中都可以用，android 还有自己的实现，有AsyncTask 和IntentService ,但如果用java中Executor或是IntentService需要用广播或是Handler把结果传递给UI主线程进行展示。。。。