### 什么是Glide? 
Glide，就像 Picasso，可以从多个源去加载和显示图片，同时也兼顾缓存和在做图片处理的时候维持一个低内存消耗。它已经在 Google 官方 APP （如 Google 2015开发者大会的应用程序）中使用了， 是一个性能较好的图片加载库[github地址](https://github.com/bumptech/glide)

### 一个不错的中文Glide的博客文章
[Glide中文](http://mrfu.me/2016/02/28/Glide_Series_Roundup/)
### Glide的基本用法
关于我对Glide的几点理解
* 可以设置Glide的全局配置，如设置缓存的大小，网络连接的方式等。[配置官方文档](https://github.com/bumptech/glide/wiki/Configuration)
* 默认的网络连接库用的是glide的自己的，但它同样也支持OKhttp和Volley,如果你的项目用了OKHttp或是Volley,那么可以对Glide进行配置，从而使得Glide用的是你的网络连接库。[配置文档](https://github.com/bumptech/glide/wiki/Integration-Libraries)
* Glide使用了缓存机制，默认情况下会先从缓存中拿取资源，如果你不想用缓存资源，那么可以使用signature()（详情看下面代码）方法对加载图片进行签名，如果签名不同，就会重新加载图片，而不实用缓存
* 可以使用override（）和thumbnail（）方法进行图片进行压缩从定义尺寸，（详情看下面代码）
* 还可以使用priority（）方法设置图片加载的优先级。（详情看下面代码）
* 加载合适大小的图片,,首先确定imageView的大小,然后根据imageView的大小对url进行拼接,然后显示 使用的是BaseGlideUrlLoader和DataModel （详情看下面代码）
        public interface BitmapCallBack {
            public void callBack(Bitmap bitmap);
        }

        public interface DataModel{
            public String buildUrl(int width, int height);
        }

        public class MyUrlLoader extends BaseGlideUrlLoader<DataModel>{
            public MyUrlLoader(Context context){
                super(context);
            }

            @Override
            protected String getUrl(DataModel model, int width, int height) {
                return model.buildUrl(width,height);
            }
        }

        public class MyDataModel implements DataModel{
            String url;

            public MyDataModel(String url){
                this.url = url;
            }

            @Override
            public String buildUrl(int width, int height) {
                return url+getImageSize(width,height);
            }
        }


        public static String getImageSize(int width, int height) {
            return String.format("?imageView2/0/w/%s/h/%s", width, height);
        }

        public void downImage(Context context,ImageView imageView,String url){
            downImage(context,imageView,url,defaultRes);
        }

        public void downSmallSmallImage(Context context,ImageView imageView, String url) {
            downSmallSmallImage(context,imageView,url,defaultRes);
        }

        public void downSmallImage(Context context,ImageView imageView, String url) {
            downSmallImage(context,imageView,url,defaultRes);
        }

        public void downBigImage(Context context,ImageView imageView, String url) {
            downBigImage(context,imageView,url,defaultRes);
        }

        public void downBigBigImage(Context context,ImageView imageView, String url) {
            downBigBigImage(context,imageView,url,defaultRes);
        }

        public void downImage(Context context,ImageView imageView,String url,int defaultRes){
            Glide.with(context).load(url).placeholder(defaultRes).into(imageView);
        }

        public void downSmallSmallImage(Context context,ImageView imageView, String url,int defaultRes) {
            Glide.with(context).load(url).override(100,100).placeholder(defaultRes).into(imageView);
        }

        public void downSmallImage(Context context,ImageView imageView, String url,int defaultRes) {
            Glide.with(context).load(url).override(200,200).placeholder(defaultRes).into(imageView);
        }

        public void downBigImage(Context context,ImageView imageView, String url,int defaultRes) {
            Glide.with(context).load(url).override(600,600).placeholder(defaultRes).into(imageView);
        }

        public void downBigBigImage(Context context,ImageView imageView, String url,int defaultRes) {
            Glide.with(context).load(url).override(800,800).placeholder(defaultRes).into(imageView);
        }

        public void downImagePriority(Context context,ImageView imageView,String url){
            downImagePriority(context,imageView,url,defaultRes);
        }

        public void downImagePriority(Context context,ImageView imageView,String url,int defaultRes){
            Glide.with(context).load(url).priority(Priority.HIGH).placeholder(defaultRes).into(imageView);
        }

        //加载合适大小的图片,,首先确定imageView的大小,然后根据imageView的大小对url进行拼接,然后显示
        public void downCustomImage(Context context,ImageView imageView , String url){
            downCustomImage(context,imageView,url,defaultRes);
        }

        public void downCustomImage(Context context,ImageView imageView , String url,int defaultRes){
            Glide.with(context).using(new MyUrlLoader(context)).load(new MyDataModel(url)).placeholder(defaultRes).into(imageView);

        }

        public void downImageWithoutCache(Context context,ImageView imageView,String url){
            downImageWithoutCache(context,imageView,url,defaultRes);
        }

        public void downImageWithoutCache(Context context,ImageView imageView,String url,int defaultRes){
            Glide.with(context).load(url).signature(new StringSignature((flag++)+"")).placeholder(defaultRes).into(imageView);
        }


        //获取图片的bitmap
        public void getPicBitmap(Context context, ImageView imageView, String url, int defaultResource, final BitmapCallBack callBack) {
            Glide.with(context).load(url).asBitmap().placeholder(defaultResource).into(new SimpleTarget<Bitmap>() {
                @Override
                public void onResourceReady(Bitmap resource, GlideAnimation<? super Bitmap> glideAnimation) {
                    callBack.callBack(resource);
                }
            });
        }