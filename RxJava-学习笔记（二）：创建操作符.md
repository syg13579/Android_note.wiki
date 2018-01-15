通过上篇文章我们知道了RxJava的基本用法，但每次使用都需要我们单独去创建观察者和被观察者对用户来说会比较繁琐，且代码也相对较多。RxJava框架给我提供了提供各种操作符来操作。这篇主要列举一些RxJava对一些创建操作符

### just
    创建只发送特定数据对被观察者。


        //相当于顺序调用onNext("test")和onNext("test2")，然后调用onComplete方法。
        Flowable.just("1","2").subscribe(new FlowableSubscriber<String>() {
            @Override
            public void onSubscribe(Subscription s) {
                s.request(Long.MAX_VALUE);
            }

            @Override
            public void onNext(String s) {

            }

            @Override
            public void onError(Throwable t) {

            }

            @Override
            public void onComplete() {

            }
        });

### fromArray
    fromArray用来接受任意长度对数组 生成被观察者


        //相当于顺序调用onNext("1") onNext("2") onNext("2")然后调用onComplete方法。
        Flowable.fromArray("1","2","3").subscribe(new FlowableSubscriber<String>() {
            @Override
            public void onSubscribe(Subscription s) {
                s.request(Long.MAX_VALUE);
            }

            @Override
            public void onNext(String s) {

            }

            @Override
            public void onError(Throwable t) {

            }

            @Override
            public void onComplete() {

            }
        });

### empty


        //生成一个空的被观察者，相当于只调用onComplete方法。
        Flowable.empty().subscribe(new FlowableSubscriber<Object>() {
            @Override
            public void onSubscribe(Subscription s) {
                s.request(Long.MAX_VALUE);
            }

            @Override
            public void onNext(Object o) {

            }

            @Override
            public void onError(Throwable t) {

            }

            @Override
            public void onComplete() {

            }
        });

### error


        //生成一个被观察者，相当于只调用onError方法。
        Flowable.error(new Throwable()).subscribe(new FlowableSubscriber<Object>() {
            @Override
            public void onSubscribe(Subscription s) {
                s.request(Long.MAX_VALUE);
            }

            @Override
            public void onNext(Object o) {

            }

            @Override
            public void onError(Throwable t) {

            }

            @Override
            public void onComplete() {

            }
        });

### never


        //生成一个被观察者，不调用任何方法。
        Flowable.never().subscribe(new FlowableSubscriber<Object>() {
            @Override
            public void onSubscribe(Subscription s) {
                s.request(Long.MAX_VALUE);
            }

            @Override
            public void onNext(Object o) {

            }

            @Override
            public void onError(Throwable t) {

            }

            @Override
            public void onComplete() {

            }
        });

### fromIterable

 
        List<String> list = new ArrayList<>();
        list.add("1");
        list.add("2");
        list.add("3");
        list.add("4");

        //生成一个被观察者，顺序调用list的中元素对应的onNext方法 ，然后调用onComplete ，类似fromArray
        Flowable.fromIterable(list).subscribe(new FlowableSubscriber<Object>() {
            @Override
            public void onSubscribe(Subscription s) {
                s.request(Long.MAX_VALUE);
            }

            @Override
            public void onNext(Object o) {

            }

            @Override
            public void onError(Throwable t) {

            }

            @Override
            public void onComplete() {

            }
        });


### timer


        //timer 时间操作符，延迟1秒后调用onNext(0)，然后调用onComplete()事件
        Flowable.timer(1, TimeUnit.SECONDS).subscribe(new FlowableSubscriber<Long>() {
            @Override
            public void onSubscribe(Subscription s) {
                s.request(Long.MAX_VALUE);
            }

            @Override
            public void onNext(Long aLong) {

            }

            @Override
            public void onError(Throwable t) {

            }

            @Override
            public void onComplete() {

            }
        });

### interval


        //延迟1秒后调用onNext()，然后每间隔两秒调用一次onNext方法
        //如果你运行了上面的代码，会发现interval操作符会无限执行，永不停止，那么应该怎么停止呢？这里就需要过滤操作符take了，为避免打乱文章顺序，这个也是后面再详细介绍
        Flowable.interval(1, 2,TimeUnit.SECONDS).subscribe(new FlowableSubscriber<Long>() {
            @Override
            public void onSubscribe(Subscription s) {
                s.request(Long.MAX_VALUE);
            }

            @Override
            public void onNext(Long aLong) {

            }

            @Override
            public void onError(Throwable t) {

            }

            @Override
            public void onComplete() {

            }
        });

### intervalRange


        //上面说到interval操作符是从0开始发送数据，如果我们需要指定发送范围，那么可以使用intervalRange操作符
        Flowable.intervalRange(1, 10,2,1,TimeUnit.SECONDS).subscribe(new FlowableSubscriber<Long>() {
            @Override
            public void onSubscribe(Subscription s) {
                s.request(Long.MAX_VALUE);
            }

            @Override
            public void onNext(Long aLong) {
                //aLong 从1-10，初始间隔2秒，之后间隔1秒发送一次
            }

            @Override
            public void onError(Throwable t) {

            }

            @Override
            public void onComplete() {

            }
        });

### range / rangeLong

如果你不需要延迟发送数据，但是需要确定一个数据的范围可以采用range或者是rangeLong，后者的数据类型是long，可以使用的范围更加广，其他完全是一样的，其用法如下：
//int类型范围
Flowable.range(0, 5)
        .subscribe(x -> Log.i("tag", String.valueOf(x)));

//long类型范围
Flowable.rangeLong(Integer.MAX_VALUE,  5L)
        .subscribe(x -> Log.i("tag", String.valueOf(x)));

上述输出都是从第一个数开始直接输出到最后一个数（第二个参数也是数量，而不是尾数）然后调用onComplete事件，中间没有间隔延迟。

