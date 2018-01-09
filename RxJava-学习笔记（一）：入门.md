第一次在简书上写文章，希望能坚持下来，，接下来简单整理下RxJava 2的相关知识。

###  一 ：相关概念
RxJava ,  Rx 是ReactiveX的缩写 ，ReactiveX是Reactive Extensions的缩写 ，所以RxJava就是基于java语言的异步与响应式变成的代码库。

RxJava 是基于开发者模式的，主要有四个部分 被观察者（生产者）  观察者（消费者） 订阅   事件（商品）  ，管说概念有可能会不好理解，据一个小控件的点击事件的🌰 


       view.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                
            }
        });

如所以 ，textView 是被观察者  onClickListener是观察者 ， setOnclickListener就是订阅的过程。观察者收到的就是view的点击事件。

### 二：RxJava实例
如上所说 ，我们需要建立一个观察者：

        FlowableSubscriber<String> flowableSubscriber = new FlowableSubscriber<String>() {
            @Override
            public void onSubscribe(Subscription s) {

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
        };

