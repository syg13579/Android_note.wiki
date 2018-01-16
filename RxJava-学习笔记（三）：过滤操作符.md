上篇是创建操作符，这一篇总结以下过滤操作符

### filter


        //过滤操作符，可以在test方法中书写过滤条件，本例中过滤掉值小于2的值
        Flowable.just(1,2,3,4).filter(new Predicate<Integer>() {
            @Override
            public boolean test(Integer integer) throws Exception {
                return integer >=2;
            }
        }).subscribe(new FlowableSubscriber<Integer>() {
            @Override
            public void onSubscribe(Subscription s) {
                s.request(Long.MAX_VALUE);
            }

            @Override
            public void onNext(Integer integer) {

            }

            @Override
            public void onError(Throwable t) {

            }

            @Override
            public void onComplete() {

            }
        });

### take

        //过滤操作符，限制发射数据的数量
        Flowable.just(1,2,3,4).take(3).subscribe(new FlowableSubscriber<Integer>() {
            @Override
            public void onSubscribe(Subscription s) {
                s.request(Long.MAX_VALUE);
            }

            @Override
            public void onNext(Integer integer) {

            }

            @Override
            public void onError(Throwable t) {

            }

            @Override
            public void onComplete() {

            }
        });

### takeLast 
    
        //过滤操作符，如果要筛选出最后几个元素的话可以使用takeLast操作符，比如选取最后3个元素
        Flowable.just(1,2,3,4).takeLast(3).subscribe(new FlowableSubscriber<Integer>() {
            @Override
            public void onSubscribe(Subscription s) {
                s.request(Long.MAX_VALUE);
            }

            @Override
            public void onNext(Integer integer) {

            }

            @Override
            public void onError(Throwable t) {

            }

            @Override
            public void onComplete() {

            }
        });

### firstElement / lastElement


        //过滤操作符，如果要筛选出第一个元素
        Flowable.just(1,2,3,4).firstElement().subscribe(new MaybeObserver<Integer>() {
            @Override
            public void onSubscribe(Disposable d) {
                
            }

            @Override
            public void onSuccess(Integer integer) {

            }

            @Override
            public void onError(Throwable e) {

            }

            @Override
            public void onComplete() {

            }
        });

### first / last


        //过滤操作符，当被观察者不发送任何元素时，才发送该默认值 ，当被观察者发送元素时，只发送第一个元素
        Flowable.just(5,4,3)
                .first(2) //2是默认元素 ，当被观察者不发送任何元素时，才发送该默认值 ，当被观察者发送元素时，只发送第一个元素
                .subscribe(new Consumer<Object>() {
            @Override
            public void accept(Object o) throws Exception {
                Log.e("ddd",""+o);
            }
        });

### firstOrError / lastOrError

上述说到的firstElement操作符，如果为空元素的时候不会发生任何异常，如果你需要在空的时候抛出异常，可以使用firstOrError操作符
lastOrError 同firstOrError

### elementAt / elementAtOrError

如果需要指定发射第几个元素（注意这里的参数为索引值），可以使用elementAt操作符（支持越界），如果希望越界后抛出异常，可以使用elementAtOrError操作符

### ofType

        //筛选特定类型的数据，可以采用ofType操作符
        Flowable.just("2",4,3)
                .ofType(Integer.class)
                .subscribe(new Consumer<Object>() {
            @Override
            public void accept(Object o) throws Exception {
                Log.e("ddd",""+o);
            }
        });

### skip / skipLast

如果需要跳过若干个元素，或者跳过一段时间，可以使用skip或者skipLast操作符

### ignoreElements

如果你不关心发送的元素，只关心onComplete和onError事件，可以使用ignoreElements操作符，他会把当前被观察者转换成Completable类型的被观察者

### distinct / distinctUntilChanged

如果想过滤掉重复的元素，可以使用distinct操作符,如果只需要过滤连续重复的元素，则可以使用distinctUntilChanged操作符

### timeout

如果需要过滤超时操作，可以使用timeout操作符

### throttleFirst

如果你需要在一段时间内只响应第一次的操作，比如说一段时间内连续点击按钮只执行第一次的点击操作，throttleFirst操作符就可以满足这个需求，使用例子如下

### throttleLast / sample

除了throttleFirst，有对应的throttleLast操作符，它的功能和sample操作符相同，都是隔一段时间采集一个元素

### throttleWithTimeout / debounce

假设有一种即时显示搜索结果需求，要求一段时间用户不输入才响应请求搜索结果，这样的需求可以使用throttleWithTimeout操作符或者debounce操作符


