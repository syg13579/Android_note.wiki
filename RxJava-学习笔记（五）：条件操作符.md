这一篇总结条件操作符
### all

        //要判断所有元素是否满足某个条件，可以使用all操作符，它接受一个Predicate，其中的test方法用于判断某个元素是否满足条件，最终输出是否所有元素都满足条件
        Flowable.just(4, 5, 6).all(new Predicate<Integer>() {
            @Override
            public boolean test(Integer integer) throws Exception {
                return integer>3;
            }
        }).subscribe(new SingleObserver<Boolean>() {
            @Override
            public void onSubscribe(Disposable d) {
                
            }

            @Override
            public void onSuccess(Boolean aBoolean) {

            }

            @Override
            public void onError(Throwable e) {

            }
        });

### ambArray


        //ambArray操作符可以从多个被观察者中选择第一个发射元素的被观察者进行处理，其他被观察者则抛弃  只会处理第二个被观察者，输出结果为3,4,5
        Flowable.ambArray(Flowable.timer(1, TimeUnit.SECONDS),Flowable.just(1,2,3)).subscribe(new FlowableSubscriber<Number>() {
            @Override
            public void onSubscribe(Subscription s) {
                s.request(Long.MAX_VALUE);
            }

            @Override
            public void onNext(Number number) {

            }

            @Override
            public void onError(Throwable t) {

            }

            @Override
            public void onComplete() {

            }
        });

### contains


        //判断被观察者是否包含某一个元素，可以使用contains操作符 返回true
        Flowable.just(1,2,3,4)
                .contains(2).subscribe(new SingleObserver<Boolean>() {
            @Override
            public void onSubscribe(Disposable d) {

            }

            @Override
            public void onSuccess(Boolean aBoolean) {

            }

            @Override
            public void onError(Throwable e) {

            }
        });

### any

我们观察contains的源码会发现，实际上它调用的是any操作符，any操作符可以判断是否存在某一个元素满足一定的条件，用法和all操作符类似，也是接受一个Predicate

### isEmpty

要判断一个被观察者是否发射过元素，可以使用isEmpty操作符

### defaultIfEmpty

defaultIfEmpty操作符只能在被观察者不发送数据时发送一个默认的数据，如果需要发送更多数据，则可以使用switchIfEmpty操作符，发送自定义的被观察者作为替代

### sequenceEqual

如果要对比两个被观察者发射的元素队列，可以使用sequenceEqual操作符，它只关心两个发射队列的元素、元素发射顺序、和最终状态，而不关心他的时间

### takeUntil

如果想执行到某个条件就停止事件，可以使用takeUntil操作符，它接受一个Predicate来定义停止条件，

### takeWhile

takeWhile操作符和takeUntil操作符类似，但是takeWhile只接受Predicate，而且Predicate中的test方法返回true才执行被观察者的事件

### skipUntil

skipUntil操作符接收一个被观察者，知道该被观察者发送事件之前，第一个被观察者所有发送的元素将被抛弃，例如：

Flowable.intervalRange(0, 10, 0, 1, TimeUnit.SECONDS)
        .skipUntil(Flowable.timer(3, TimeUnit.SECONDS))
        .subscribe(ele -> Log.i("tag", String.valueOf(ele)));
  上述代码中，表示intervalRange生成的被观察者前3秒的发送的元素都会被抛弃，所以最终输出结果为3,4,5,6,7,8,9。

### skipWhile

skipWhile操作符可以接受一个Predicate用于控制跳过开始一段数据，比如：

Flowable.intervalRange(0, 5, 0, 100, TimeUnit.MILLISECONDS)
        .skipWhile(longItem -> longItem < 2)
        .subscribe(ele -> Log.i("tag", String.valueOf(ele)));
  上述例子中，少于2的元素将会被跳过，即输出2,3,4，要注意的是，如果.skipWhile(longItem -> longItem > 2)是不会跳过任何发射元素的，因为skipWhile操作符只会过滤一开始的数据，不能跳过中间或者以后的数据。

