这一篇总结一下合并聚合操作符
### startWith / startWithArray


        //在被观察者发送元素之前插入元素或者被观察者，发送顺序为：1，2，3，4，5，6
        Flowable.just(4, 5, 6)
                .startWith(Flowable.just(2, 3))
                .startWith(1).subscribe(new FlowableSubscriber<Integer>() {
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

### concat / concatArray


        //concat操作符可以连接最多4个的被观察者，他们的顺序是串行执行
        Flowable.concat(Flowable.just(1),Flowable.just(2)).subscribe(new FlowableSubscriber<Integer>() {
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

### merge / mergeArray


        //merge操作符也是合并多个被观察者，但他们合并后是按照时间线并行执行
        Flowable.merge(Flowable.just(1),Flowable.just(2)).subscribe(new FlowableSubscriber<Integer>() {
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

### concatDelayError / mergeDelayError

使用concat和merge操作符时，如果遇到其中一个被观察者发出onError事件则会马上终止其他被观察者的事件，如果希望onError事件推迟到其他被观察者都结束后才触发，可以使用对应的concatDelayError或者mergeDelayError操作符


