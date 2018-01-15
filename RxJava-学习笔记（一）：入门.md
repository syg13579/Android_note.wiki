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

        //新建一个观察者
        FlowableSubscriber<String> flowableSubscriber = new FlowableSubscriber<String>() {
            @Override
            public void onSubscribe(Subscription s) {
                s.request(Long.MAX_VALUE);//请求多少事件，这里表示不限制 需要这句话
            }

            @Override
            public void onNext(String s) {
                //onNext事件处理
            }

            @Override
            public void onError(Throwable t) {
                //onError事件处理
            }

            @Override
            public void onComplete() {
                //onComplete事件处理
            }
        };

观察者有onNext  onError  onComlete几个方法，下面创建一个被观察者，


        //被观察者
        Flowable<String> flowable = Flowable.create(new FlowableOnSubscribe<String>() {
            @Override
            public void subscribe(FlowableEmitter<String> e) throws Exception {
                //订阅观察者时的操作
                e.onNext("111");
                e.onNext("222");
                e.onNext("333");
                e.onComplete();

            }
        },BackpressureStrategy.BUFFER);

下面是订阅的动作：

        //被观察者订阅一个观察者
        flowable.subscribe(flowableSubscriber);

### Consumer
    上面可以看到FlowableSubscriber中我们只关心onNext方法，其他方法如果我们我们不需要，那么可以用Consumer来作为观察者


        //被观察者订阅一个Consumer类型观察者，改类型的观察者只接受onNext的方法调用
        flowable.subscribe(new Consumer<String>() {
            @Override
            public void accept(String s) throws Exception {

            }
        });

### Observable和Observer
    被观察者除了Flowable以外还有Observable，它的使用方法和Flowable大体相似


        //被观察者
        Observable<String> observable = Observable.create(new ObservableOnSubscribe<String>() {
            @Override
            public void subscribe(ObservableEmitter<String> e) throws Exception {
                e.onNext("1");
                e.onNext("2");
                e.onNext("3");
                e.onComplete();
            }
        });

        //观察者
        Observer<String> observer = new Observer<String>() {
            @Override
            public void onSubscribe(Disposable d) {
                
            }

            @Override
            public void onNext(String s) {

            }

            @Override
            public void onError(Throwable e) {

            }

            @Override
            public void onComplete() {

            }
        };
        
        //被观察者订阅观察者
        observable.subscribe(observer);

### Observable和Flowable
    通过上面两个例子，发现Observable和Flowable其中前者不需要背压（BackPressure）参数和请求资源(request)操作，其他都是大体相似的，那么他们两个有什么区别呢？分别什么时候用呢？

  这两者区别十分明显，Observable不支持背压，而Flowable支持背压（背压是什么？后面再说，先明白区别）。关键是什么时候用呢，下面根据官方的建议：

使用Observable - 不超过1000个元素、随着时间流逝基本不会出现OOM - GUI事件或者1000Hz频率以下的元素 - 平台不支持Java Steam(Java8新特性) - Observable开销比Flowable低

使用Flowable - 超过10k+的元素(可以知道上限) - 读取硬盘操作（可以指定读取多少行） - 通过JDBC读取数据库 - 网络（流）IO操作

### BackPressure（背压）
  了解了Observable和Flowable的区别，我们还不知什么叫做背压，下面我们来简单了解下概念。所谓背压就是生产者（被观察者）的生产速度大于消费者（观察者）消费速度从而导致的问题。

  举一个简单点的例子，如果被观察者快速发送消息，但是观察者处理消息的很缓慢，如果没有特定的流（Flow）控制，就会导致大量消息积压占用系统资源，最终导致十分缓慢。

  怎么优化和减少这种情况后面再探讨，不过可以注意到，Flowable创建的时候已经设置了BackpressureStrategy，而且Subscriber使用了request来控制最大的流量。



